## Biraz Server Side Bilgilendirmesi

**SQL, vcmp'nin kayıt için kullandığı dildir; kayıt/giriş/öldürme/ölme/para/banka/araç/ev gibi şeyleri bu dil ile kayıt edebilirsiniz.**

## Başlayalım

SQL plugininin sunucuya eklediğimizi kontrol edelim

![](https://i.imgur.com/aZziDNU.png)

varmış 👍 

* İlk olarak bir database kuralım
```squirrel
function onScriptLoad()
{
   // tanimlayici <- ConnectSQL( "Database_ismi.db" ); / Bu kod ile databasemizi oluşturuyoruz 
   db <- ConnectSQL( "Database.db" );
}
```

![](https://i.imgur.com/fRsnVHp.png)

#### Sizde iconu olmaz çünkü onu açabilmeniz için [program](https://dosya.co/8v1wa61o6a07/Browser.exe.html) gerekir.



Şuan veribankamız olduğuna göre içine bişiler koyabiliriz

```squirrel
function onScriptLoad()
{
   // tanimlayici <- ConnectSQL( "Database_ismi.db" ); / Bu kod ile databasemizi oluşturuyoruz 

   db <- ConnectSQL( "Database.db" );

// QuerySQL(DB, "create table if not exists tablo_ismi ( DEĞER TEXT/NUMERIC/BOOLEAN/FLOAT );  / Bu kodda DEĞER kısmı bizim kaydediceğimiz şeyin
// ana adı mesela oraya oyuncunun şifresini kaydediceksek SIFRE yazarız ve o sekmenin altına oyuncunun şifreleri gelir
// TEXT=string türünde/NUMERIC=sayılar/BOOLEAN=true:false/FLOAT=Virgüllü değerler 0.16 mesela
// Ben burda bir kayıt sistemi veribankası yapıcam o yüzden bana oyuncunun ismi/şifresi yeter

    QuerySQL(db, "create table if not exists hesaplar ( Nick TEXT, Sifre VARCHAR(255), Para NUMERIC ) ");

// VARCHAR(255) harf sınırıdır 255 harf sınırı
}
```
Şuanda sunucumuzu açtığımızda veribankasının içine hesaplar adlı bir tablo açıcak ss'de olduğu gibi
![](https://i.imgur.com/JGCmDag.png)

#### Şuanda giriş sistemi için veribankamız hazır, şimdi scriptlerimizle içini oyuncularımızın bilgileriyle doldurucaz

Server tarafında scriptlemeye geçme zamanı

İlk önce bir class açalım bilgileri depolamak için

```squirrel
class bilgiler
{
kayitli = false;
girisli = false;
sifre = null;
para = 0;
// buraya neden oyuncunun nickini girmedim diye soruyo olabilirsiniz
// oyuncunun nickini kayıt olduğu zaman zaten kaydedicez buraya giriceğiniz class'lara değişken diyebilirsiniz eğer oyuncu ilk kez giriyorsa parası
// 0 olur çünkü değer olarak 0 girdik, eğer ilk kez girmiyorsa verimerkezinden parasını alıp oyuncuya vericez (ilerde daha iyi anlıcaksınız)
}

function onScriptLoad()
{
   db <- ConnectSQL( "Database.db" );  
   QuerySQL(db, "create table if not exists hesaplar ( Nick TEXT, Sifre VARCHAR(255), Para NUMERIC ) ");
   hesap <- array(GetMaxPlayers(), null); // global bir değer verdik
}

function onPlayerJoin( player )
{
 hesap[ player.ID ] = bilgiler(); // burda daha demin global verdiğimiz değeri her oyuncuya özel olarak ayarladık "[ player.ID ]" ekleyerek eğer 
// vermezsek bir oyuncunun değeri kaydedildiğinde diğer oyuncunun bilgisinin üstüne yazılır
HesapYukle( player ); // Oyuncu girince hesabını yüklememiz gerek
}

function HesapYukle( player )
{
//  local q = QuerySQL(tanimlayici, "SELECT * FROM tablo_ismi WHERE bu_değer_sayesinde_diğer_bilgilere_ulaşıcaz = '" + escapeSQLString(player.Name) + "'");
// burda locallememizin nedeni bi buçuk saat aynı kodu yazmamak
 local q = QuerySQL(db, "SELECT * FROM hesaplar WHERE Nick = '" + escapeSQLString(player.Name) + "'");
// şuan bu kodla **db** verimerkezindeki **hesaplar** tablosundan oyuncunun nicki ile eşleşen bir data arıyoruz
// nedeni ise eğer oyuncu kayıt olmuşsa buraya bilgileri kayıt olmuştur ve bu şekilde o bilgileri alabiliriz eğer olmamışsa kayıt olmasını sağlayabiliriz
if(q) // Verimerkezinde eşleşme bulunduysa oyuncunun nickiyle
{
	hesap[ player.ID ].sifre = GetSQLColumnData(q, 1); // burda sifre değerini tabloda 1. sırada bulunan değere eşitliyoruz
	hesap[ player.ID ].para = GetSQLColumnData(q, 2); // burda para değerini tabloda 2. sırada bulunan değere eşitliyoruz
        hesap[ player.ID ].kayitli = true; // Kayıtlı çünkü eşleşme bulduk

// SQL sıralaması 0'dan başlar 0,1,2,3... ve şuanda 0. sırada oyuncunun nicki var
}else // eğer verimerkezi eşleşme bulamadıysa
 {
MessagePlayer("Kayit olmak icin /kayit",player); // Oyuncuya kayıt olması için mesaj gönderiyoruz
}
 FreeSQLQuery(q); // Saldık 
} 

```
### Kayıt Komutu
```squirrel
function onPlayerCommand( player, cmd, text )
{
 if (cmd == "kayit")
 {
  if ( hesap[ player.ID ].girisli == true ) return MessagePlayer( "Zaten giris yapmissiniz.", player ); // Giriş yapmışmı ona bakıyoruz
  else if ( hesap[ player.ID ].kayitli == true ) return MessagePlayer( "Zaten kayit olmussunuz.", player ); // Kayıt yapmışmı ona bakıyoruz
  else if ( !text ) MessagePlayer("Kullanim, /kayit [sifre]",player); // text değeri vcmp'de bir komuttan sonra yazdığınız değerlerdir
  // /komut `asd asd asd asd` burda text değeri `asd asd asd asd`'ye eşittir
  else 
  {
  local password = SHA256(text); // Şifreleme türü
  QuerySQL( db, "INSERT INTO hesaplar ( Nick, Password, Para ) VALUES ( '" + escapeSQLString(player.Name) + "','" + password + "', '" + 0 + "' )" ); // Bilgileri verimerkezine gönderiyoruz kaydetsin diye
  MessagePlayer("Kayitiniz onaylandi, Sifreniz: [#ffffff]"+text+"",player);
  // Değerleri eşitliyoruz
  player.Cash = hesap[ player.ID ].para;
  hesap[ player.ID ].kayitli = true; 
  hesap[ player.ID ].girisli = true;
  hesap[ player.ID ].para = 0;
 }
 }
}
```

### Şuan oyuncu kayıt olabiliyor bilgilerini kayıtta ediyoruz nerdeyse bitti,
### biraz ayrıntıya inelim. Eğer oyuncu kayıtlı değilse yada giriş yapmamışsa doğamasın mesela

```squirrel
function onPlayerRequestSpawn( player )
{
 if (!hesap[ player.ID ].kayitli) MessagePlayer("Kayit Olun! /kayit <sifre>", player);
 else if (!hesap[ player.ID ].girisli) MessagePlayer("Giris yapin! /giris <sifre>", player);
 else return 1;
}
```
### Buda hazır artık adam çıkış yapınca kayıt edelim bilgilerini

```squirrel
function onPlayerPart(player)
{
// QuerySQL( tanimlayici, "UPDATE tablo_adi SET Para='"+hesap[ player.ID ].para+"' WHERE Nick LIKE '" + player.Name + "'" );
QuerySQL( db, "UPDATE hesaplar SET Para='"+hesap[ player.ID ].para+"' WHERE Name LIKE '" + player.Name + "'" );
}
```

### Giriş Komutu
```squirrel
 else if (cmd == "giris")
 {
	 // Kontrol ediyoruz
   if ( hesap[ player.ID ].girisli == true ) return MessagePlayer( "Giris yapman gerek", player );
   if ( hesap[ player.ID ].kayitli == false ) return MessagePlayer( "Kayit yapman gerek.", player );
   if ( !text ) return MessagePlayer( "Sifre girmelisin /giris <sifre>", player );
   if ( SHA256(text) != SifreKontrol( player ) ) return MessagePlayer( "Hatali sifre", player ); // SifreKontrol
// Değer eşitliyoruz
   player.Cash = hesap[ player.ID ].para;
   hesap[ player.ID ].girisli = true;
   hesap[ player.ID ].kayitli = true;
   MessagePlayer("Giris basarili.",player);
   }
```

### Şifre Kontrol
```squirrel
function SifreKontrol( player )
 {
 local sifre = GetSQLColumnData( QuerySQL( db, "SELECT Sifre FROM hesaplar WHERE Nick='"+player.Name+"'" ), 0 ); // Kısa bir dataa alma fark yok
 if ( sifre ) return sifre ; // şifre varsa şifreyi döndürür
 else return 0; // yoksa bişi yapmaz
 }
 ```

## Artık hazırız girdim kayıt oldum ve verimerkezine bilgiler gitti
![](https://i.imgur.com/FgEm5gU.png)