## Şimdi biraz kodlama yapalım

`İlk olarak örnek olması amacıyla oyuncu sunucuya girdiğinde cliente oyuncunun parasını gönderelim.`

_Sunucumuzun script dosyasına girelim ve **onPlayerJoin** fonksiyonunu bulalım_

![](https://i.imgur.com/9uAkOyn.png)

Buraya önceden gösterdiğim [fonksiyonlarla](https://github.com/codekafasi/VCMP/wiki/Client-Server-Fonksiyon) client'e bilgi gönderelim

```squirrel
function onPlayerJoin( player )
{
 SendDataToClient( player, 1 , player.Cash ); // Oyuncu sunucuya girince cliente oyuncunun bilgilerini gönderiyoruz şuan bitti 👍 
 Message(""+player.Cash); // Ben herzaman bilgi doğrumu diye böyle bir şey yaparım bunu koymanıza gerek yok
}
```


## Client tarafına geçelim

Gönderdiğimiz bilgileri almak için client tarafınada bişiler yazmamız gerek :D

İlk olarak clientte bu kodu bulalım

![](https://i.imgur.com/NYpxsTQ.png)

Bulduktan sonra o kodu buna dönüştürelim,
```squirrel
function Server::ServerData(stream)
{
 local StreamReadInt = stream.ReadInt(), // stream.ReadInt() ve stream.ReadString() squirrelin kendi kodları fakat biz bunları burda uzun yazmak 
 StreamReadString = stream.ReadString(); // yerine sadece StreamReadInt ve StreamReadString yazarak kullanabilicez
 switch (StreamReadInt.tointeger())
 {
  case 1:
   local data = StreamReadString; // "data"yı tanımladık
   // Soruyo olabilirsiniz olmayadabilirsiniz ama yinede açıklıcam
  // Yukarda data'yı açıklamamızın nedeni şuan fonksiyonda "data" değeri ilk kez geçiyo, ne olduğunu bilmiyor o yüzden ilk önce öğretmemiz gerek
   ParaGoster(data) // Fonksiyonu çalıştırdık
 }
}
```

ParaGoster fonksiyonunu yapalım şimdide,

```squirrel

// Clientte ilk önce tanımlamalar gelir
    
Para <-
{
Yazi = null
// Buraya neler yapicaksak siralayabiliriz ama yanlış anlamayın burda sadece tanımlıyoruz değerleri
}

// Para array'imizin içindekileri almak için Para.<array değerlerinden biri>  
// Örnek Para.Yazi
function ParaGoster(data)
{
    Para.Yazi = GUILabel(VectorScreen(sX * 0.1, sY * 0.1), Colour(232, 232, 232), ""); // GUILabel vb. wikide var
// Yukarıda sX sY değerleri oyuncunun ekranının pozisyonlarıdır bu değerleri verebilmek için client scriptinizin en başına bunları koyun
// sX <- GUI.GetScreenSize().X;
// sY <- GUI.GetScreenSize().Y;
    Para.Yazi.FontSize = 60; // Bu ayarlar wikide bulunmakta (Yazının büyüklüğü)
    Para.Yazi.Text = data+"$"; // Önceden datayı tanımladık o yüzden script datanın ne olduğunu biliyor (oyuncunun parasının değeri)
    Console.Print("aldim:"+data); // Buda hata testi için koymanıza gerek yok
}
```

#### Oyuna girip bi bakalım bence :D

![](https://i.imgur.com/LgEehMC.png)

#### Fakat şöyle bir uyarı geçiyim onPlayerJoin'de bazen client tarafa data göndermeyi es geçebilir o yüzden oyuncuya data göndermeden önce bir kaç şey koymanız gerekebilir bu sayede ilk önce onları yapar ve data göndermeyi es geçmez

## Örnek
```squirrel
function onPlayerJoin( player )
{
 Message(""+player.Cash); // Ben herzaman bilgi doğrumu diye böyle bir şey yaparım bunu koymanıza gerek yok
 // Bişilerden sonra Client çalışsın
 SendDataToClient( player, 1 , player.Cash ); // Oyuncu sunucuya girince cliente oyuncunun bilgilerini gönderiyoruz şuan bitti 👍 
}
```
