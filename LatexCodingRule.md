# LaTeXコーディング規約

### ファイル形式
* メインのLaTeXファイル名は main.tex あるいは XXXX-main.tex とする
  * 名前に "main.tex" を含むファイルは他には作成しない
  * ```ls *main.tex``` でメインファイルが特定できるように
* 漢字コードは UTF-8、改行コードは LF (Line Feed)とする
  * 漢字コードと改行コードの確認には ```nkf --guess``` が使える
* パラグラフは適宜改行する
  * 1行80-100字程度とする
  * 1行が長くなりすぎると latexdiff の処理時間が非常に長くなる
  * 1行が長くなりすぎると git diff した時にどこが修正されたか分かりにくい

### バージョン管理(git, subversion)
* メインのPDFファイル, *.aux, *.blg, *.dvi, *.log はバージョン管理の下には置かない
  * XXXX-main.pdfを残しておきたい(or 配布したい)場合には、GitHubのリリースの添付書類とする、Slackでシェアする、など
* 管理するもの: *.tex, *.bbl, *.bib, 図のファイル, 特殊なスタイルファイル
* メインファイルと同じディレクトリに、```.gitignore``` を置く
  * LaTeXディレクトリ用標準.gitignoreファイル: [.gitignore](https://gist.github.com/wistaria/d723ba9290a0afef7ad82b6248543182/raw/.gitignore)
    * texファイルを複数に分けていた場合，main.* 以外にも*.auxファイルなど生成されるので、そちらもignoreする必要があると思います[(参考)中西gitignore](https://gist.github.com/ken-nakanishi/fb2c26c76ee31c6df226d499b967204e#file-tex-gitignore)(中西)

### latexmk
* メインファイルと同じディレクトリに、latexmk用の設定ファイル ```.latexmkrc``` を置く
  * latexmk用標準設定ファイル: [.latexmkrc](https://gist.github.com/wistaria/7fb67578447726d05b76d3a273c6bd65/raw/.latexmkrc)
* ファイル名が規約通りであれば ```latexmk *main.tex``` でコンパイルできるはず

### 一般
* 頻繁に(少なくともcommit前には必ず)スペルチェックを行う
* 二重引用符・引用符は、バッククオート(``` ` ```)とクオート(``` ' ```)を使って正しく書く。二重引用符(``` " ```)やスマートクオート(``` “ ``` や ``` ” ```)は使わない
  * 二重引用符: ``` ``abc'' ```
  * 一重引用符: ``` `abc' ```
* 古い記法を使わない(中西)
  * 例えば ~~`{\rm }`~~,~~`\rm{}`~~ -> `\textrm{}`or`\mathrm{}`(中西)
  * (参考)`\RequirePackage[l2tabu, orthodox]{nag}`と入れておくとコンパイル時に古いTeXコマンドに警告を出せる(中西)

### 数式
* 全ての数式に番号を付ける
* 一つの式を改行して続ける時はまとめてひとつの数式番号
* align環境の中でsplit環境を正しく使う

### 図
* 図はJPEGやPNGではなく、EPSあるいはPDFとする
  * EPSは最近は使わないほうが好ましいようです[参考](https://texwiki.texjp.org/?dvipdfmx%2F%E7%94%BB%E5%83%8F%E3%81%AE%E3%81%A8%E3%82%8A%E3%81%93%E3%81%BF#eps) (中西)

### 参考文献
* アブストラクト等で、「参考文献」が不要な場合には、以下のように ```\begingroup``` と ```\endgroup```で囲んで ```\section```コマンドを再定義すればよい
   ```
   \begingroup
   \renewcommand{\section}[2]{}
   \bibliography{biblist}
   \endroup
   ```