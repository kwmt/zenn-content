---
title: "1/1から変わるAppleの年齢確認。個人開発者は何を確認すればいい？"
emoji: "🪪"
type: "tech"
topics: ["ios", "swift", "appstore", "個人開発"]
published: false
---

2027年1月1日から、カリフォルニアで18歳未満のユーザーが新しく Apple Account を作るときは、**保護者による年齢確認**が必要になります。Apple は 2026年12月23日に開発者向けページ「Age assurance frameworks and updates」を更新して、この内容を明らかにしました。

「日本向けの個人アプリにも関係あるの？」「Declared Age Range API って入れないといけないの？」が気になったので、公式ページを読んで整理しました。あわせて、自分のアプリで確認した結果も書いておきます。

:::message alert
この記事は 2026年12月29日時点の Apple 公式ページをもとにしています。年齢確認のルールは地域ごとに頻繁に変わります。実装の前には必ず[公式ページ](https://developer.apple.com/support/age-assurance/)を確認してください。法的な判断が必要なときは専門家に相談してください（Apple も FAQ で同じことを書いています）。
:::

## 12/23の更新で何が発表されたか

大きく分けて3点です。

| 地域 | 内容 |
| --- | --- |
| カリフォルニア | 2027/1/1 から、18歳未満の新規 Apple Account には保護者による年齢確認が必要。1/1以降に作られたアカウントは、アプリが要求すれば年齢区分が自動で共有される（iOS / iPadOS / macOS 27.3 以降） |
| アラバマ | 法律（HB161）は 2027/1/1 に施行されるが、規則づくりが終わっていないため、Apple は対応の展開を**一時停止** |
| インドネシア・UAE | Apple Account への新しい年齢確認の要件が「まもなく」適用される（日付は未発表） |

ほかの地域の状況は、公式ページでは次のようになっています。

- **テキサス**：2026/6/4 以降に作られたアカウントについては、すでに年齢区分が自動で共有されている。未成年はファミリー共有グループへの参加が必要。
- **ブラジル**：ユーザー本人（または保護者）が同意したときに年齢区分が共有される。
- **ユタ・ルイジアナ**：「Coming soon」。

## Declared Age Range API のおさらい

アプリがユーザーの**年齢区分**（年齢そのものではない）を受け取るための API です。押さえておきたい点は次の3つです。

1. **対象地域かどうかの判定**：`AgeRangeService.isEligibleForAgeFeatures` で、そのユーザーが追加の年齢関連義務のある地域にいるかを判定できる。iOS / iPadOS 26.4 以降では `requiredRegulatoryFeatures` でも確認でき、公式ページいわく「アプリ側で地域のリストを持つ必要はない」。
2. **年齢区分の取得**：年齢の区切り（age gate）を指定して問い合わせると、下限・上限つきの範囲が返る。
3. **確認方法のシグナル**：本人の申告（`selfDeclared`）か保護者の申告（`guardianDeclared`）かが分かる。iOS 26.5 以降は、確認済みの年齢は `confirmed` という1つの値で返るように変わった。古い値（`paymentChecked` / `governmentIDChecked`）を前提にしたコードは更新が必要。

SwiftUI では、だいたい次のような形になります。

```swift
import SwiftUI
import DeclaredAgeRange

struct ContentView: View {
    @Environment(\.requestAgeRange) private var requestAgeRange

    var body: some View {
        Button("年齢区分を確認") {
            Task { await checkAgeRange() }
        }
    }

    private func checkAgeRange() async {
        do {
            // 追加の年齢関連義務がある地域のユーザーかどうか
            guard try await AgeRangeService.shared.isEligibleForAgeFeatures else {
                return
            }
            // 13歳・16歳を区切りとして年齢区分を問い合わせる
            let response = try await requestAgeRange(ageGates: 13, 16)
            switch response {
            case .sharing(let range):
                // range.lowerBound / range.upperBound / range.ageRangeDeclaration
                print(range)
            case .declinedSharing:
                // 共有を拒否された場合の扱いを決めておく
                break
            @unknown default:
                break
            }
        } catch {
            // エラー処理
        }
    }
}
```

:::message
上のコードは構成をイメージしてもらうための例です。プロパティやメソッドの正確な形、必要な Capability（Declared Age Range）の設定は、[Apple のドキュメント](https://developer.apple.com/documentation/declaredagerange)で確認してください。
:::

ビルドの要件は **iOS / iPadOS 26.2 SDK 以降、Xcode 26.2（17C52）以降**です。なお、App Review の審査プロセス自体は「変更なし」と明記されています。

## 日本向けの個人アプリにも関係ある？

ポイントは「**その地域で配信しているか**」です。公式ページの FAQ では、法律で求められる地域では Declared Age Range API でユーザーの年齢を確認する必要がある、と書かれています。18+ のアプリでも同じです。年齢制限の責任は開発者にある、とも明記されています。

つまり、日本向けに作ったアプリでも、App Store Connect の配信地域に**米国が含まれていて、カリフォルニアやテキサスのユーザーが使える状態**なら、確認が必要になる可能性があります。

確認手順は次のとおりです。

1. App Store Connect →「価格および配信状況」で、配信国・地域に米国（やブラジル）が入っているか確認する。
2. 入っていれば、アプリの性質（年齢で出し分ける機能があるか、年齢レーティング）を確認する。
3. 必要なら Declared Age Range API の組み込みを検討する。配信をやめる地域を決める、という判断もありうる。

## Sandbox でのテスト

iOS / iPadOS 26.2 以降では、Sandbox 環境で次のパターンをテストできます。

- いろいろな年齢区分
- 地域による制限
- 保護者の承認状態の変化
- 同意の取り消し

保護者が同意を取り消すと、Apple がアプリの起動を止めます。サーバー側では App Store Server Notifications の `RESCIND_CONSENT` で取り消しを受け取れます。サブスクを持つアプリなら、ここも確認しておくと安心です。

詳しくは [Testing Age Assurance in Sandbox](https://developer.apple.com/documentation/storekit/testing-age-assurance-in-sandbox) を参照してください。

## 自分のアプリで確認したこと

<!-- TODO: 実際の確認結果に置き換える -->

- **ねこのまいにち**：配信地域＝（TODO）／年齢で出し分ける機能＝（TODO）／判断＝（TODO）
- **マチリンガル**：配信地域＝（TODO）／年齢で出し分ける機能＝（TODO）／判断＝（TODO）
- 対応した／しなかった理由：（TODO）

## まとめ：地域ごとに増えるルールにどう追いつくか

- 1/1 にカリフォルニアの年齢確認が始まる。対象は1/1以降に作られたアカウント。
- アラバマは一時停止、インドネシア・UAE・ユタ・ルイジアナは「これから」。
- 自分で地域リストを持たずに、`isEligibleForAgeFeatures` / `requiredRegulatoryFeatures` に判定を任せる設計にしておくと、地域が増えても追いつきやすい。
- [Age assurance frameworks and updates](https://developer.apple.com/support/age-assurance/) は今後も更新されるので、定期的にチェックする。

## 参考

- [Age assurance frameworks and updates - Apple Developer（ニュース、2026/12/23）](https://developer.apple.com/news/age-assurance-frameworks-and-updates)
- [Age assurance frameworks and updates - Apple Developer（サポートページ）](https://developer.apple.com/support/age-assurance/)
- [New Apple Account Rules for California Teens Start January 1 - MacRumors](https://www.macrumors.com/2026/12/23/apple-account-rules-california/)
- [How Apple's lawsuit quietly delayed Alabama's age assurance law - AppleInsider](https://appleinsider.com/articles/26/12/23/how-apples-lawsuit-quietly-delayed-alabamas-age-assurance-law)
