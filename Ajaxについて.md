<h3>なぜ調べようと思ったか</h3>
    <a>Jsonの勉強をしていた時に、Ajaxという言葉が出てきて「Ajaxって何？」となったから</a>
<h3>Ajax(Asynchronous JavaScript + XML)とは</h3>
    <a>
        <p>
            <li>
                Webブラウザ上でクライアントサイド・スクリプトとして動くJavaScript(XMLHttpRequest)が直接Webサーバと通信を行い、<br>
                取得したデータを用いて表示するHTMLを更新する。<br>
                ↓<br>
                <b>Webブラウザ ⇔ Webサーバ</b>でやりとりするのではなく<br>
                <b>JavaScript ⇔ Webサーバ</b>でやりとりする。(Webブラウザとのやりとりが一般的)
            </li>
        </p>
        <p>
            <li>
                Webブラウザの代わりにXMLHttpRequestが通信を行うため、<b>非同期通信</b>が可能に。(同期通信もできる)<br>
                →サーバからのリクエストを待っている間に別の処理が行える。<br>
                 リロードしなくてもページの内容を変えられる。
            </li>
        </p>
        <p>
            <li>
                DOMを使ってXMLやHTMLを操作する。<br>
                更新に必要なデータのみをやり取りするため、送信するデータ量は同期通信より少なくなり、サーバへの負担が抑えられる。<br>
                <br>
                ・DOM：HTMLやXML文書を扱うためのAPIで、プログラムからHTMLやXMLの各要素を用意に参照・制御できる。<br>
                HTMLやXMLをツリー構造として展開し、アプリケーション側に文章を伝え、加工や変更をしやすくなる。
            </li>
        </p> 
        <p>
            <li>
                Google検索におけるサジェスト機能や、Googleマップにおける地図の表示部分に利用されている。<br>
                →マップにおいて、移動するとリアルタイムで地図が更新される
            </li>
        </p>
    </a>
<h3>調べてみて</h3>
    <a>普段自分が使っている様々なアプリに使われていて、かなり身近な技術だと思った。<br>
    今後Web系の案件をする際にもしかしたら出てくるかもしれないので覚えておきたい。
    </a>
<h3>参考にしたサイト</h3>
    <a href="http://e-words.jp/w/Ajax.html">Ajax（Asynchronous JavaScript + XML）とは　IT用語辞典 e-Words</a><br>
    <a href="https://qiita.com/hisamura333/items/e3ea6ae549eb09b7efb9">初心者目線でAjaxの説明</a><br>
    <a href="https://www.atmarkit.co.jp/ait/articles/0708/23/news134.html">いまさら聞けない、“Ajax”とは何なのか？</a><br>
    <a href="https://wa3.i-3-i.info/word12672.html">Ajaxとは</a>