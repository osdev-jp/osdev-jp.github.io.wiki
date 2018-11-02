# Takym
* [FC2 ブログ](http://takymsystems.blog.fc2.com)
* [FC2 ブログ - 目次](https://takymsystems.blog.fc2.com/blog-entry-84.html)
* [@takym0818 on Twitter](https://twitter.com/takym0818)
* [@Takym on GitHub](https://github.com/Takym)

## <a href="#UDK18onWin10" id="UDK18onWin10">UEFI(vUDK2018) on Windows 10</a>
1. NASMをインストールする。インストール先のディレクトリ名に空白を含めてはいけない。
    * 例：`C:\nasm\`
2. NASM_PREFIXとPATHにNASMのインストールディレクトリを指定する。
3. Microsoft Visual Studio 2017をインストールする。(していなければ)
4. EDK II(vUDK2018)を適当なディレクトリに配置する。そのディレクトリをWORKSPACEと呼ぶ。
5. `%WORKSPACE%\BaseTools\Bin\Win32`内に[https://github.com/tianocore/edk2-BaseTools-win32](https://github.com/tianocore/edk2-BaseTools-win32)からダウンロードしてきたツールを入れる。
6. `edksetup.bat`を実行。
7. `%WORKSPACE%\Conf\tools_def.txt`から`/WX`を全て削除。
8. `build`してテストする。
