## 前提条件
* LINEアプリ。機能的には参照系のみでバックエンドのシステムと連携する
  * LINEでログインしてからバックエンドにログインさせてアカウントをひもづける？
  * バックエンドはOAuthでrest？
* テーブルは少ないがログみたいなレコードをたくさん持つDBになる？NoSQLにした方がいいかも？
* 開発はSpringBoot
  * springからさらに設定を省略（アノテーションで自動解釈）して書ける
  * 組込tomcatで起動可能
* 環境はAWS

## 検討事項
### １．SpirinBootでrestAPI構築する際の環境構成要素は？
* ミドル
  * Apache＋TomcatにSpringBootで作成したwarを設置するのが一般的？
  * Nginx＋jar(組み込みTomcat)で動かすパターンではあまり本番運用されてなさそう？
    * **→javaだと業務系が多かったりするので本番運用情報とかはあまりネットに出て来ない。。。**
    * **→docker使うならdockerでの使いやすさで判断するのが良いのでは**
* スケール
  * **→Webサーバ、APサーバともにスケールできるようにどちらもELB配下においておく**
    * **→AWSならWebサーバの代わりにLamda使うとかもアリ（従量課金に注意）**
      * さらにSpringBootをLambda上で動かせるらしい
        * [Spring BootをAWS Lambdaで動かす](http://dev.classmethod.jp/server-side/java/spring-boot-aws-lambda/)
  * DBはデータ要件見えてから考える
* CI/CD
  * よく使われるもの
    * 解析: FindBugs and/or PMD
    * 規約チェック: Checkstyle
    * メトリクス: [SourceMonitor](http://srz-zumix.blogspot.jp/2013/07/jenkins-sourcemonitor-plugin.html) or [SonarQube](http://qiita.com/yo1000/items/0af36c8bc5e944c1e42a)  
    あたり？
  * jenkins
    * **jenkinsfileを使うと良い**
      * 今までjenkins画面上で書いていたタスクをjenkinsfileに書ける。それをgitリポジトリに入れてjenkinsと連携させれば、jenkinsfileを参照してタスク実行してくれる
        * [jenkinsのpipeline入門(jenkinsfile)](http://kimulla.hatenablog.com/entry/2017/01/31/002055)
  * docker
    * 「タグ作成をトリガにjenkinsでイメージを自動作成」「作成したイメージをdocker registryにpush」
    * 「リリースはdocker registryから環境にイメージ配ってdocker run」
    * dockerコンテナは web+AP+db の組み合わせをcomposeで作る？
      * **→Docker Registryについては、AWSなら「[Amazon EC2 Container Registry (ECR)](http://docs.aws.amazon.com/ja_jp/AmazonECR/latest/userguide/what-is-ecr.html)」が便利**
      * **→コンテナ管理は[Amazon EC2 Container Service（ECS）](http://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/Welcome.html)が便利**
        * **この辺りはCDCチームにノウハウがあり高田さんが詳しい！**

### ２．SpiringBootでrestAPI実装する際のツール構成要素は？
* ビルドツール： Maven or Gradle。ほんの触りだけ見た感じだとGradleの方が取っ付きやすそうな気がしたけど、Mavenの方がシェアが多い？
  * **→Gradleだとビルド以外のこともスクリプトでできるので便利**
    * 現場的にはMavenの方が慣れてそうなのでMavenになりそう
* Rest対応： @RestControllerを使って、@RequestMapping(value="/hey", method=RequestMethod.POST) とかやればルーティングされる。リクエスト値：@RequestParam もしくは Map型、リクエストヘッダ：@RequestHeader、リクエストボディ：@RequestBodyは引数で受け取る。
* DBアクセス： InsertとSelectメインでJOINもなさそうなのでORMのJPA(実装はHibernate)でいいのでは？
  * **→IPAで良さそう**
    * Doma(2way-sql)というのもある
  * ORMに慣れてない人ならMybatisあたりでSQLベースで取得する
* バリデーション： Bean Validation(実装はHibernate Validator)、Spring Validation。[使い分けの例](http://terasolunaorg.github.io/guideline/5.3.0.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html)
* ログ： SLF4J（実装はLogback）
  * **→docker/AWSで動かすなら、ログは標準出力に吐いてcloudwatchで見れるようにすると便利。jsonで吐くと見やすく整形してくれる。保管はS3で**
    * [コンテナインスタンスでの CloudWatch Logs の使用](http://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/using_cloudwatch_logs.html)
* 認証・認可：Spring-Securityとか、Spring Security OAuthとか
* ビュー： 不要。使うならThymeleaf

### 参考メモ
* [Apacheとnginxどちらを採用すべきかメリット・デメリット比較](http://qiita.com/pink/items/7709218310b5cf11eabe)
* ★[Spring Boot 使い方メモ](http://qiita.com/opengl-8080/items/05d9490d6f0544e2351a)
* ★[SpringBootとSpring Security OAuth2で自作OAuthサーバと認証する](http://qiita.com/AkihiroTakamura/items/d430d2b7e19777e996be)
* [TERASOLUNA Server Framework for Java (5.x) Development Guideline](http://terasolunaorg.github.io/guideline/5.3.0.RELEASE/ja/)
