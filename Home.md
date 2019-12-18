
# Chocolayte.org向けパッケージ作成に関する参考情報

- [CreatePackages · chocolatey/choco Wiki](https://github.com/chocolatey/choco/wiki/CreatePackages)
    - パッケージ作成の基本ルールはここを見ればいい。
- [Package Validation · chocolatey/package-validator Wiki](https://github.com/chocolatey/package-validator/wiki)
    - レビューの際にチェックされる項目一覧。`Requirements`, `Guidelines`, `Suggestions`, `Notes` という4種の遵守度合いがある。上3つがそれぞれ **must**, **should**, **may** ぐらいの度合いと思われる。

## 実際に指摘を受けた項目

- [ProjectSourceUrlDoesNotMatchProjectUrl · chocolatey/package-validator Wiki](https://github.com/chocolatey/package-validator/wiki/ProjectSourceUrlDoesNotMatchProjectUrl)
    - `projectUrl`タグと`projectSourceUrl`タグの値が同じ場合に指摘されるガイドライン。`projectUrl`と`projectSourceUrl`の値は異なるべき、ということらしい。`projectSourceUrl`の値を異なる値にするか、タグ自体を削除すれば指摘されなくなる。
- [ReleaseNotesNotEmpty · chocolatey/package-validator Wiki](https://github.com/chocolatey/package-validator/wiki/ReleaseNotesNotEmpty)
    - `releaseNotes`タグが空の場合に指摘されるガイドライン。`releaseNotes`を書いたからには何かしらのリリースノートかURLを指定するべき、ということのようだ。ソフトウェアにリリースノート的なものがなければ、`releaseNotes`タグを削除してしまえばよい。
