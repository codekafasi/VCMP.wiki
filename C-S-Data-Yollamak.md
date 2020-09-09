# Fonskiyon Açıklamaları

**Server Side**'a eklediğimiz **SendDataToClient** fonksiyonunu öğrenelim,

```squirrel
 SendDataToClient( 
 player, // Oyuncuyu belirtir,
 1, // Client'te bu sayı ile alıcaz
 player.Cash // Cliente göndermek istediğimiz bilgi biz şuan oyuncunun nakit parasını gönderiyoruz
 ); 
```

#### Normal Hali
```squirrel
 SendDataToClient( player, 1, player.Cash ); 
```

Client Side'dan Server Side'a yollamak isterseniz kod nerdeyse aynıdır sadece fonksiyon ismi değişiktir
```squirrel
SendDatatoServer( 
datam, // Scriptimizin içinde tanımlanmış local
1 //Server Side'da bu sayı ile alıcaz
);
```

#### Normal Hali
```squirrel
SendDataToServer(datam, 61);
```