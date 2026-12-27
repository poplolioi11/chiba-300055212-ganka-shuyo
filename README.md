# 《眼科輯要》（大館敬，元治元年抄本，千葉大學附屬圖書館亥鼻分館，國書 300055212） / Ganka shūyō — A Japanese Compendium of Ophthalmology, Manuscript Copy of 1864

《眼科輯要》是日本江戶時代的眼科醫書。大館敬在文政丁亥（1827）自序中列舉《銀海精微》《審視瑤函》等書，並說明為何要比較漢籍與西洋眼科著述。千葉大學亥鼻分館藏本由榎本篤齋署名抄寫，卷末繫元治元年（1864）。漢文自序、日文凡例與分門記述可對讀，用於考察眼疾分類、眼科器械名稱及醫學知識的傳抄。

一冊 34 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Ganka shūyō is an Edo-period Japanese compendium of ophthalmology. In his preface dated 1827, 大館敬 compares Chinese medical classics with Western writing on eye care. The Chiba University manuscript bears the copyist’s name 榎本篤齋 and a colophon dated 1864. Its literary Chinese preface, Japanese introductory notes and entries support the study of disease classification, names of ophthalmic instruments and the circulation of medical knowledge.

All 34 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300055212-ganka-shuyo/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055212) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055212/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055212-ganka-shuyo)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[分幅文字](reading.txt)　[無幅號文字 · One line per column](continuous.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

第 002 幅收封面題簽，第 004 至 032 幅收自序、凡例、正文及卷末抄記，合計 540 欄。先讀右面 R，再讀左面 L，各面由右至左，每欄由上往下。「004L01」即第 004 幅左面右起第一個有字欄。第 005 幅自序署文政丁亥（1827），第 032 幅抄記署元治元年（1864）。第 008 幅分項與總計保留原寫。第 033 幅右下角細字位置見[版面索引](regions.tsv)，另見[逐幅記錄](frames.tsv)。

每欄另起一行。〔 〕標小字或夾注，〔右｜左〕為雙行小注。保留片假名與圈記。〖 〗為暫讀，□ 為未辨。 分幅文字及 PDF 按幅排列，PDF 頁邊列欄號，頁首連至原圖。無幅號文字每欄一行。各閱讀格式均不補現代標點。版面記錄共 853 個區塊，其中 540 個有主欄編號。相鄰欄框可能因手寫筆勢而重疊。

第 002 図の題簽と、第 004 図から第 032 図までの自序、凡例、本文、書写奥書を合わせて 540 行です。右側から左側へ、各行は上から下へ読みます。片仮名と丸印を残し、現代の句読点は補っていません。〔 〕は小字や注記を示し、二行の割注は〔右｜左〕の順に記しました。〖 〗は仮の読み、□は判読できない字です。第 033 図右下の書き込みは本文の行数に含めていません。

The reading text comprises 540 handwritten columns, including the cover title slip in frame 002 and the text from the preface to the copyist’s colophon in frames 004–032. Read the right side first and each side from right to left. Frame 005 dates the preface to 1827. Frame 032 dates the copy to 1864. The small inscription at the lower right of frame 033 is indexed separately. The 853 layout regions include the 540 numbered columns. Their bounding boxes may overlap.

Each reading format preserves Japanese kana and circles without adding modern punctuation. Each column starts on a new line. The PDF gives column identifiers and links to source images. The continuous text omits frame headings. Brackets 〔 〕 mark annotations or small writing. Paired lines appear in 〔right｜left〕 order. Tentative readings use 〖 〗 and unread characters use □.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 100 段欄內成對的〔 〕，包括小標題、夾注及小字。單獨的原書括號照錄，不跨欄補配。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- This index covers paired brackets within a column, including short headings and annotations. Unpaired manuscript brackets remain literal. The offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標欄內成對的〔 〕、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 38 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 38 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300055212-ganka-shuyo/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。按原幅、左右半面與直欄記錄漢字、片假名、夾注和圈點。分別標示自序與抄記年代。第 008 幅分項數和總數照錄，未據算術改動底本。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. Frame, side and column identifiers locate kanji, kana, notes and punctuation. Dates in the preface and colophon are distinguished. Counts in frame 008 are transcribed as written even where the sum differs.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館，DIG-CBUL-10830，79397。第 005 幅為文政丁亥自序署款，第 032 幅為元治元年抄記。第 008 幅四項合計 52，原文總數寫作「六十有二症」。未附館方影像。僅供歷史研究。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-10830, 79397. Source DOI 10.20730/300055212. See frame 005 for the preface date and frame 032 for the copy date. The four counts in frame 008 add to 52 while the text gives 62. No library images are included. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《眼科輯要》（大館敬，元治元年抄本，千葉大學附屬圖書館亥鼻分館，國書 300055212） / Ganka shūyō — A Japanese Compendium of Ophthalmology, Manuscript Copy of 1864*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300055212-ganka-shuyo/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055212-ganka-shuyo/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
