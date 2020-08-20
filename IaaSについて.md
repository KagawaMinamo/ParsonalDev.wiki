<a>
    前回の「PaaSについて」の続きでIaaSをまとめてます。
</a>
<h3>IaaS(Infrastructure as a Service)とは</h3>
    <a>
        <p>
            <li>
                ネットワークや仮想サーバなど情報システムの稼働に必要なインフラを、インターネット経由で利用できるサービス<br>
                ↓
                データベースなどのプラットフォームはユーザ側で用意する必要があるが、<br>
                OSやミドルウェアは選べるためアプリを開発する際の自由度はSaaSやPaaSよりも高くなっている
            </li>
        </p>
        <p>
            <li>
                サーバを利用する際に必要なハードウェアのスペックやOSを、<br>
                ユーザーが自由に選定してネットワーク経由で利用することが可能
            </li>
        </p>
        <p>
            <li>
                Amazon Elastic Compute Cloud(Amazon ES2)やGoogle Compute Engineなどが具体例として挙がる<br> 
            </li>
        </p>
    </a>
<h3>Amazon EC2について</h3>
    <a>
        <h4>IaaSの一種である<href = "https://aws.amazon.com/jp/ec2/?did=ft_card&trk=ft_card">Amazon Elastic Compute Cloud</href>についても調べてみた</h4>
        ・AWSで利用できるサービスの一つで、AWS上に仮想サーバを構築して自由に利用できる<br>
        →ストレージなどの機能追加するときは、AWSの他のサービスと組み合わせて使用できる<br>
        ・必要に応じて利用量(スペック)の変更ができるため、アクセス増加にも対応できる<br>
        →スペックを変更しても、データベースの移行やDNSの切り替えなどの作業は必要ない<br>
        ・仮想サーバのことをインスタンスと呼び、用途に合わせて種類やサイズの変更ができる
    </a>
<h3>IaaSを図でまとめてみる</h3>
<img src ="https://user-images.githubusercontent.com/69186578/90704783-5ece3700-e2cc-11ea-8714-36d6b5ac4020.png"><br>
<h3>IaaSのメリット・デメリット</h3>
    <h4><b>メリット</b></h4>
        <a>
            ・インフラ運用を安価でベンダーに任せられる<br>
            ・開発するための環境をユーザ側で用意する必要がない
        </a>
    <h4><b>デメリット</b></h4>
        <a>
            ・システムの更新やセキュリティ対策はユーザ側で行なわなければならない<br>
            ・サーバ管理やセキュリティ対策などのスキル、専門知識が必要になるためSaaSやPaaSよりも敷居が高い
        </a>
<h3>SaaS、PaaS、IaaSの提供されているサービスの差も簡単に図にまとめてみる</h3>
    <img src ="https://user-images.githubusercontent.com/69186578/90704806-6e4d8000-e2cc-11ea-8c4c-50386875c79b.png"><br>
    <a>
        SaaSはアプリケーションまで提供している、カスタマイズはできない<br>
        PaaSはプラットフォームまで提供している、プログラミング言語は決められたものしか使えない<br>
        IaaSはインフラまで提供している、セキュリティなどは自分で行う
    </a>
<h3>調べてみて</h3>
    <a>
        開発の自由度が高い代わりにサーバなどの知識も問われるため、もう少し勉強しないと扱うのは難しいかなと思った。<br>
        PaaSとの違いで少しつまずいた部分があったので、実際に使ってみるなどして理解を深めていければと思う。
    </a>
<h3>参考にしたサイト</h3>
    <a href="https://bitdays.jp/saas/30850/">SaaS、PaaS、IaaSの違いとサービス例を比較！</a><br>
    <a href="https://www.cloud-ace.jp/column/detail01/">SaaSとは？中学生でもわかるPaaS、IaaSとの違いを説明</a><br>
    <a href="https://www.gate02.ne.jp/column/54/">IaaSってどんなもの？初心者でもわかる意味や特徴とは</a><br>
    <a href="https://www.gate02.ne.jp/column/51/">IaaSとPaaSの特徴は？2つの違いを理解しよう</a><br>
    <a href="https://www.gate02.ne.jp/column/51/">SaaS、PaaS、IaaSとは。3分で理解するそれぞれの違いとクラウド基礎知識について</a><br>
    <a href="https://www.gate02.ne.jp/column/51/">IaaSとPaaSの特徴は？2つの違いを理解しよう</a><br>

<h3>Amazon EC2について参考にしたサイト</h3>
    <a href="https://www.wafcharm.com/blog/ec2-for-beginners/">【EC2ってなに？】初心者でもわかる簡単 AWS 用語解説</a><br>
    <a href="https://techblog.nhn-techorus.com/archives/14797">Amazon EC2を初めて使う人に！注意すべきポイントは？</a><br>