# LaTeXコーディング規約

### ファイル形式
* メインのLaTeXファイル名は main.tex とする
* 漢字コードは UTF-8、改行コードは LF (Line Feed)とする
  * 漢字コードと改行コードの確認には ```nkf --guess``` が使える
* パラグラフは適宜改行する
  * 1行80-100字程度とする
  * 1行が長くなりすぎると latexdiff の処理時間が非常に長くなる
  * 1行が長くなりすぎると git diff した時にどこが修正されたか分かりにくい

### バージョン管理(git, subversion)
* メインのPDFファイル, 一時ファイル(\*.aux, \*.blg, \*.dvi, \*.logなど)はバージョン管理の下には置かない
  * XXXX-main.pdfを残しておきたい(or 配布したい)場合には、GitHubのリリースの添付書類とする、Slackでシェアする、など
* 管理するもの: \*.tex, \*.bib, 図のファイル, 特殊なスタイルファイル
  * \*.bbl が必要となることもある(arXiv投稿時など)
  * 古いbblファイルが残っていると不具合の原因となる
* メインファイルと同じディレクトリに、```.gitignore``` を置く
  * LaTeXディレクトリ用標準.gitignoreファイル: [.gitignore](https://raw.githubusercontent.com/github/gitignore/main/TeX.gitignore)
* 参考: https://github.com/todo-group/latex-template
  * github actionの例も含まれている

### latexmk
* メインファイルと同じディレクトリに、latexmk用の設定ファイル ```.latexmkrc``` あるいは ```latexmkrc``` (ドットなし)を置く [参考](https://texwiki.texjp.org/?Latexmk)
* 使用するlatexの種類に応じて ```latexmk -gg -pdflua main.tex``` (lualatexの場合)のようにしてコンパイルする

### 一般
* 頻繁に(少なくともcommit前には必ず)スペルチェックを行う
* 二重引用符・引用符は、バッククオート(``` ` ```)とクオート(``` ' ```)を使って正しく書く。二重引用符(``` " ```)やスマートクオート(``` “ ``` や ``` ” ```)は使わない
  * 二重引用符: ``` ``abc'' ```
  * 一重引用符: ``` `abc' ```
* 古い記法を使わない
  * 例えば ~~`{\rm }`~~,~~`\rm{}`~~ -> `\textrm{}`or`\mathrm{}`
  * (参考)`\RequirePackage[l2tabu, orthodox]{nag}`と入れておくとコンパイル時に古いTeXコマンドに警告を出せる
  * (参考)ChkTeXやLaCheckを使用すると、古い記法やtypoをチェックできる

### 数式
* 全ての数式に番号を付ける
* 一つの式を改行して続ける時はまとめてひとつの数式番号
* align環境の中でsplit環境を正しく使う

### 図
* 図はJPEGやPNGではなく、PDFとする
  * EPSは使わない [参考](https://texwiki.texjp.org/?dvipdfmx%2F%E7%94%BB%E5%83%8F%E3%81%AE%E3%81%A8%E3%82%8A%E3%81%93%E3%81%BF#eps)

### 参考文献
* アブストラクト等で「参考文献」が不要な場合には、以下のようにすればよい
 ```latex
\renewcommand{\refname}{}
 ```
