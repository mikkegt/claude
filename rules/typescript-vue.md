---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.vue"
---

# TypeScript と Vue

receptron/centaur（MIT）の `rules/typescript.md` と `docs/vue.md` から、案件を選ばないものだけを移した。CSS の書き方、i18n、import のパスの書き方は、作業するリポジトリの慣習に従う。

## TypeScript

- NEVER `any` を使わない。型の分からない値は `unknown` で受ける
- NEVER `as` で型を言い張らない。型ガード（`const isUser = (x: unknown): x is User => …`）で確かめる。`as const` は対象外
- MUST Zod のスキーマがあるなら、型は `z.infer<typeof schema>` で作る。同じ形の型を手で書かない
- MUST パッケージを上げる・移行するときは、対象バージョンの API を確かめる

## Vue

- MUST 新しいコンポーネントは Composition API で書く
- NEVER `v-html` を使わない。外から来た文字列がそのまま HTML として動く（XSS）
- MUST 子から親へは `emit` で伝える。関数を props で渡さない
- MUST `v-for` の `:key` には項目の ID を使う。index を使うと、行を削除・並べ替えしたときに、入力中の値やフォーカスが隣の行に移る
- MUST 既存の `:key` を変える前に `git log -S':key=' -- <ファイル>` で理由を確かめる
- MUST ボタンを隠す・無効にすることを権限チェックの代わりにしない。画面を通らずに API を呼べるので、判定はサーバー側に置く
