<a>
    前回の「SaaSについて」の続きでPaaSをまとめてます。
</a>
<h3>PaaS(Platform as a Service)とは</h3>
    <a>
        <p>
            <li>
                アプリケーションを実行するためのプラットフォーム(ハードウェアとかOS)をインターネットを経由して提供するサービス<br>
                ↓<br>
                SaaSの考え方をさらに深化させたもの(つまり、SaaSよりも後にできている)になり、<br>
                プラットフォームを大規模なデータセンターなどに用意して、その上にサービスを開発する<br>
                →SaaSと違ってこちらは<u>自分でカスタマイズできる</u>
            </li>
        </p>
        <p>
            <li>
                作成やテスト、デプロイなどアプリケーションのライフサイクル全体を同じ統合環境内で扱う<br>
                →簡単に管理できるようになる
            </li>
        </p>
        <p>
            <li>
                Amazon Web ServiceやMicrosoft AzureなどがPaaSにあたる<br>
                →基本的に従量課金制が一般的(使った分だけ料金を払う)
            </li>
        </p>
    </a>
    <h3>PaaSを図でまとめてみる(AWSを参考に描いてます)</h3>
    <img src ="https://user-images.githubusercontent.com/69186578/90479537-cc158700-e169-11ea-9b2f-4cf8a660f5f0.png"><br>
    <h3>PaaSのメリット・デメリット</h3>
        <h4><b>メリット</b></h4>
            <a>
                ・サーバの設置やOSのインストール、ネットワークの設定などの開発プラットフォームを大幅に省略できる<br>
                ・アプリケーション開発後のプラットフォーム環境のメンテナンスも提供側が実施するためコスト削減にも
            </a>
        <h4><b>デメリット</b></h4>
            <a>
                ・使用できるプログラミング言語やデータベースはPaaSが提供しているものだけになる<br>
                ・開発環境はあらかじめ設定されたものしか利用できない
            </a>
<h3>調べてみて</h3>
    <a>AWSやAzureなど、よく話題に上がっていて様々なアプリで使われているため結構身近に存在しているなと思った。<br>
    自分でカスタマイズできるという点が開発者にとって便利なのかなと思う反面、<br>
    言語はPaaS側に合わせないと利用できない部分を見ると、今の私が利用するにはかなり勉強が必要な分野だと感じた。<br>
    まだまだ広がっていく分野だと思うので、少しでも使えるようになりたい。
    </a>
<h3>参考にしたサイト</h3>
    <a href="https://digitalidentity.co.jp/blog/seo/seo-tech/saas-paas-iaas-daas-kaisetsu.html#PaaS">SaaS、PaaS、IaaS、DaaSって何？それぞれの違いをわかりやすく説明</a><br>
    <a href="https://www.cloud-ace.jp/column/detail01/">SaaS、PaaS、IaaSとは。3分で理解するそれぞれの違いとクラウド基礎知識について</a><br>
    <a href="https://azure.microsoft.com/ja-jp/overview/what-is-paas/">PaaS とはサービスとしてのプラットフォーム</a><br>
    <a href="https://www.idcf.jp/words/paas.html">PaaSとは</a><br>
<h3>実際のサービスについて参考にしたサイト</h3>
    <a href="https://aws.amazon.com/jp/">Amazon Web Service</a><br>
    <a href="https://azure.microsoft.com/ja-jp/free/search/?&ef_id=EAIaIQobChMIje_Wp5ik6wIV0qmWCh02cgt9EAAYASAAEgJ2K_D_BwE:G:s&OCID=AID2100066_SEM_EAIaIQobChMIje_Wp5ik6wIV0qmWCh02cgt9EAAYASAAEgJ2K_D_BwE:G:s&dclid=COn7ramYpOsCFQpevQodK4cCSA">Microsoft Azure</a>