# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、36 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。以原圖畫布、左右面及直欄為定位。正文中的漢字與同欄片假名保留連讀，旁註、原寫讀點、館藏印與欠辨字另標。封套與原封面分列。

本機古籍 OCR 在 34 幅成功產生候選。末兩幅只有封底、襯紙及透墨，OCR 未成功產生候選。36 幅均依原圖判讀，再以影像雜湊與左右面、直欄的結構讀回核對。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 36 canvases were inspected against the source images with AI assistance. Local historical OCR produced candidates for 34 of 36 canvases. It returned no usable candidates for the last two, which show the back cover, endpaper, and bleed-through. Direct visual review covered all 36 canvases, and source-image hashes and page structure were verified.Image canvases, sides, and vertical columns provide source locators. Kanji and full-sized katakana remain together in the reading text. Marginal notes, written punctuation, collection stamps, and uncertain characters are marked separately. The enclosure and original cover are recorded independently. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00003872) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00003872/manifest.json)
