[petパッケージ](https://chocolatey.org/packages/pet)を例にして、nuspecのタグとChocolatey.orgのパッケージページがどう対応するか確認する。

<img width="1096" alt="chocolatey_package" src="https://user-images.githubusercontent.com/810042/90768059-23ae2100-e329-11ea-9b95-ad37393ceeb5.png">

<img width="943" alt="chocolatey_package2" src="https://user-images.githubusercontent.com/810042/90767434-307e4500-e328-11ea-9c33-7d174d96a0ae.png">

`summary`タグはパッケージの個別ページには出てこないが、パッケージ検索結果に出てくる。

<img width="992" alt="chocolatey_package3" src="https://user-images.githubusercontent.com/810042/90779337-a8ed0200-e338-11ea-8172-279a53fa6655.png">


ちなみに上記画像に対応するnuspecファイルは以下の通り。

```xml
<?xml version="1.0" encoding="utf-8"?>
<package xmlns="http://schemas.microsoft.com/packaging/2010/07/nuspec.xsd">
  <metadata>
    <id>pet</id>
    <title>pet : CLI Snippet Manager</title>
    <version>0.3.6</version>
    <authors>Teppei Fukuda</authors>
    <owners>kai2nenobu</owners>
    <summary>Simple command-line snippet manager, written in Go.</summary>
    <description><![CDATA[[pet_version]: https://img.shields.io/myget/kai2nenobu/v/pet.svg?label=pet
[pet_package]: https://www.myget.org/feed/kai2nenobu/package/nuget/pet
`pet` is written in Go, and therefore you can just grab the binary releases and drop it in your $PATH.
`pet` is a simple command-line snippet manager (inspired by [memo](https://github.com/mattn/memo)).
I always forget commands that I rarely use. Moreover, it is difficult to search them from shell history. There are many similar commands, but they are all different.
e.g.
- `$ awk -F, 'NR <=2 {print $0}; NR >= 5 && NR <= 10 {print $0}' company.csv` (What I am looking for)
- `$ awk -F, '$0 !~ "DNS|Protocol" {print $0}' packet.csv`
- `$ awk -F, '{print $0} {if((NR-1) % 5 == 0) {print "----------"}}' test.csv`
In the above case, I search by `awk` from shell history, but many commands hit.
Even if I register an alias, I forget the name of alias (because I rarely use that command).
So I made it possible to register snippets with description and search them easily.
## Features
`pet` has the following features.
- Register your command snippets easily.
- Use variables in snippets.
- Search snippets interactively.
- Run snippets directly.
- Edit snippets easily (config is just a TOML file).
- Sync snippets via Gist or GitLab Snippets automatically.
]]></description>
    <projectUrl>https://github.com/knqyf263/pet</projectUrl>
    <tags>cli snippet</tags>
    <copyright>Teppei Fukuda</copyright>
    <licenseUrl>https://github.com/knqyf263/pet/blob/master/LICENSE</licenseUrl>
    <requireLicenseAcceptance>false</requireLicenseAcceptance>
    <iconUrl>https://cdn.jsdelivr.net/gh/knqyf263/pet/doc/logo.png</iconUrl>
    <releaseNotes>https://github.com/knqyf263/pet/releases</releaseNotes>
    <docsUrl>https://github.com/knqyf263/pet/blob/master/README.md</docsUrl>
    <bugTrackerUrl>https://github.com/knqyf263/pet/issues</bugTrackerUrl>
    <packageSourceUrl>https://github.com/kai2nenobu/chocolatey-packages/pet</packageSourceUrl>
    <dependencies></dependencies>
  </metadata>
  <files>
    <file src="legal\**" target="legal" />
    <file src="tools\**" target="tools" />
  </files>
</package>
```
