論文まとめシステム - 使い方

【ファイル構成】
- papers.tex: メインファイル
- papers.bib: BibTeX文献データベース
- config.sty: 共通設定
- summaries/: 各論文の要約を格納
- summaries/example_paper.tex: 要約のテンプレート
- pdfs/: 論文PDFファイルを格納（Claude Codeで自動要約作成に使用）

【新しい論文を追加する手順】

方法1: Claude Codeを使って自動生成（推奨）
1. 論文PDFをpdfs/フォルダに配置
2. Claude Codeに「pdfs/論文名.pdf を読んで要約を作成して」と依頼
3. 自動的に以下が生成されます:
   - papers.bibへの文献情報追加
   - summaries/に要約ファイル作成
   - papers.texへの\input追加

方法2: 手動で作成
1. papers.bibに論文情報を追加
   例:
   @article{yamada2023,
     author = {Yamada, Taro},
     title = {Example Title},
     journal = {Example Journal},
     year = {2023}
   }

2. summaries/example_paper.texをコピーして新しいファイルを作成
   例: summaries/yamada2023.tex

3. 新しいファイルに論文の要約を記入
   - \paperinfo{タイトル}{著者}{年}{bibキー}を更新
   - 各セクションに内容を記入

4. papers.texの適切なセクションに以下を追加
   \input{summaries/yamada2023.tex}

【コンパイル方法】
日本語を含むため、platex + dvipdfmxを使用します。

方法1: 手動でコンパイル
platex papers.tex
pbibtex papers
platex papers.tex
platex papers.tex
dvipdfmx papers.dvi

方法2: 一行でコンパイル
platex papers.tex && pbibtex papers && platex papers.tex && platex papers.tex && dvipdfmx papers.dvi

方法3: latexmkを使用（推奨）
latexmk -pdfdvi papers.tex

※初回コンパイル後、.auxや.bblファイルが生成されます
※文献を追加した場合は、必ずpbibtexを実行してください

【自分の論文を書く際の活用法】
- イントロ: papers.pdfから関連部分を参照・引用
- 参考文献: papers.bibをそのままコピーして使用
- 引用: \cite{bibキー}で簡単に引用可能
