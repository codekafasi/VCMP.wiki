# SQL Kurulum
### squirrel plugininin plugins klasörünün içinde olduğundan emin olun


![](https://i.imgur.com/cbJ17pj.png)


### SQL Veritabanımızı kuralım (dosyayı oluşturmak)

```squirrel
function onScriptLoad()
{
// Bu kodu şiddddddetle onScriptLoad fonksiyonunda kullanmanızı öneririm
// tanımlayıcı <- ConnectSQL( "veritabanı_dosyasının_ismi.db" );
db <- ConnectSQL( "Database.db" );
// Şuan sunucuyu açtığımızda, sunucu klasörünün içine Database adında .db uzantısında bir dosya oluşturucak
}
```

### Kurduğumuz veritabanına bir tablo ve o tablonun içine column(türkçesi sütun fakat tam türkçesi yok) ekleyelim

```squirrel
function onScriptLoad()
{
db <- ConnectSQL( "Database.db" );

// Bu kodu yine şiddddddetle onScriptLoad fonksiyonunda kullanmanızı öneririm eğer tabloyu başka zaman kurmıcaksanız
// Burda göstericeğim 5 adet Veri Türü vardır,
// TEXT = string(yazı _asd_ gibi)
// NUMERIC = sayılar _123_ gibi
// BOOLEAN = true/false (türkçesi yok kısaca evet/hayır yada açık/kapalı gibi)
// FLOAT = virgüllü sayılar ( fakat squirrelde virgüllü değer girmek isterseniz virgül yerine nokta koymanız gerek Örnek: 1.2 veya 3.8231 )
// VARCHAR(sayı) = sayı kısmına yazdığınız sayı kadar karakter sayısı koyar mesela VARCHAR(2) yazarsam o sütundaki değerlerin maksimum karakter sayısı 2 olur Örnek: 12 53 as gf 1f 
// QuerySQL(yukarda dediğimiz tanımlayıcı buraya, "create table if not exists tablo_ismi ( Sütun_İsimleri VeriTürü, Sütun_İsimleri VeriTürü ) ");
 QuerySQL(db, "create table if not exists Envanter ( Isim TEXT, Para NUMERIC ) ");
}
```

#### Küçük bilgilendirme

``escapeSQLString( foksiyon/local/... )`` bu sql fonksiyonu türkçeleştirmeyi denedim fakat yapamadım bilen varsa söyleyebilir
İşlevi örnek olarak isminde saçma sapan karakterler olan oyuncuların nicklerini düzgün bir şekilde kaçırması/taşıması gibi düşünebilirsiniz
Bu fonksyionun örneği olarak
```
escapeSQLString( player.Name );
```

### Veritabanına oluşturduğumuz tablonun içine oyuncunun bilgilerini yerleştirme

```squirrel
function onPlayerJoin( player )
{
// QuerySQL( Tanimlayici, "INSERT INTO Tablo_adi( sütun_isimleri, sütun_isimleri) VALUES ( '" + girilicek_değer/localler/... + "','" + ... + "' )" );
// bir değeri bitirdikten sonra `+ "','" +` koymanız çok önemli yoksa bozulur
QuerySQL( db, "INSERT INTO Envanter( Isim, Para ) VALUES ( '" + escapeSQLString(player.Name) + "','" + 10000 + "' )" );
}
```
#### Şuanda oyuncu sunucuya girdiğinde `Isim` adlı sütunun altına oyuncunun *tam adı*, `Para` sütununun altına *10000* değeri eklenicek

### Veritabanında varolan bir veriyi nasıl düzenlerim

```squirrel
// eğer veritabanınız oyuncularınızın giriş bilgilerini depoluyosa bunu onPlayerPart fonksiyonuna ekleyebilirsiniz
// ben örnek olsun diye rastgele bir fonksiyonu kullanıcam
function onPlayerSpawn( player )
{
// QuerySQL(tanimlayici, "UPDATE tablo_adi SET sütun_ismi='" + değer + "' WHERE arıcağı_sütun='" + değer + "'");
// Ben burda oyuncunun isminden Para bilgilerini bulup değiştiricem
QuerySQL(db, "UPDATE Envanter SET Para='" + 12412421 + "' WHERE Isim='" + escapeSQLString(player.Name) + "'");
// Şuanda oyuncunun veritabanında parası *12412421* oldu
}
```

#### Küçük bilgilendirme

`FreeSQLQuery( locallediğiniz veritabanı )` bu fonksiyon önceden belirlenmiş(local) veritabanında işlemleri salar yani iptal eder bu sayede yaşanabilecek buglar önlenmiş olur

Örnek
```squirrel
// local yandaki_kod_yerine_yazıcağınız_kısaltma = QuerySQL(tanimlayici,"SELECT * FROM tablo_adi");
local c = QuerySQL(handler,"SELECT * FROM Accounts");
// Burada işlemlerini yapıyosun artık ne yapıcaksanız
// en sona alttaki gibi koyuyosunuz
FreeSQLQuery( c );
```

##### Üstteki örnek [wiki'dendir](http://wiki.thijn.ovh/index.php?title=Scripting/Squirrel/Functions/FreeSQLQuery)