*This project has been created as part of the 42 curriculum by rautus.*

# get_next_line

## Description

`get_next_line`, bir dosya tanımlayıcısından (`fd`) her çağrıda tek bir satır okuyup döndüren C fonksiyonudur. Dosya sonuna (`EOF`) gelindiğinde veya bir okuma/bellek hatası oluştuğunda `NULL` döndürür.

Projenin temel amacı C dilinde **statik değişken (`static`)** kavramını, düşük seviyeli `read()` sistem çağrısını, dinamik bellek yönetimini (`malloc` / `free`) ve `BUFFER_SIZE` değerinden bağımsız bellek sızıntısız tampon yönetimini öğrenmektir.

### Fonksiyon Prototipi

```c
char	*get_next_line(int fd);
```

### Dönüş Değerleri

- **Başarılı okuma:** Okunan satır (satır sonunda `\n` varsa dâhil edilir; dosya sonundaki son satırda `\n` yoksa sadece kalan karakterler döndürülür).
- **Dosya sonu (EOF) veya hata:** `NULL`

### Teslim Dosyaları (Mandatory)

- `get_next_line.c`
- `get_next_line_utils.c`
- `get_next_line.h`
- `README.md`

### Ele Alınan Sınır Durumları (Edge Cases)

- `fd < 0` veya `BUFFER_SIZE <= 0` durumlarında güvenli şekilde `NULL` döner.
- `read()` çağrısı `-1` döndürürse ayrılan tampon ve statik `stash` belleği serbest bırakılır, `NULL` döner.
- `BUFFER_SIZE = 1`, `42` veya `10000000` gibi çok büyük değerlerde stack taşmasını önlemek için okuma tamponu heap üzerinde `malloc` ile ayrılır.
- Satır sonu (`\n`) tam tampon boyutuna denk geldiğinde fazladan `read()` yapılmaz; bir sonraki bayta dokunulmaz.
- Boş dosya, ardışık boş satırlar (`\n`), sonunda `\n` olmayan dosya ve `stdin` (`fd = 0`) senaryoları sorunsuz işlenir.

---

## Instructions

`get_next_line` bir kütüphane (`Makefile`) üretmez; projenizdeki dosyalarla birlikte doğrudan `BUFFER_SIZE` makrosu tanımlanarak derlenir.

### Derleme

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl
./gnl
```

`-D BUFFER_SIZE=...` verilmezse `get_next_line.h` içindeki varsayılan `42` değeri kullanılır.

### Örnek Kullanım

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("test.txt", O_RDONLY);
	if (fd < 0)
		return (1);
	while ((line = get_next_line(fd)) != NULL)
	{
		printf("%s", line);
		free(line);
	}
	close(fd);
	return (0);
}
```

### Norm ve Test Kontrolü

```bash
norminette get_next_line.c get_next_line_utils.c get_next_line.h
```

---

## Algorithm & Data Structure

### Neden `struct` / bağlı liste yerine tek bir `static char *stash` kullanıldı?

Zorunlu (mandatory) kısımda aynı anda tek bir dosya tanımlayıcısı üzerinden sıralı okuma yapılır. Bir önceki `read()` çağrısından satır sonu (`\n`) sonrası arta kalan karakterleri saklamak için tek bir `static char *stash` işaretçisi yeterlidir. Bu yaklaşım hem bellek yönetimini sadeleştirir hem de kodun okunabilirliğini artırır.

### Çalışma Akışı

1. **`read_to_stash(fd, stash)`**: `BUFFER_SIZE + 1` boyutunda geçici bir tampon ayırır. `stash` içinde `\n` görülene veya `read()` fonksiyonu `0` (EOF) döndürene kadar `BUFFER_SIZE` bayt okuyup `ft_strjoin` ile `stash` sonuna ekler.
2. **`extract_line(stash)`**: `stash` başından ilk `\n` karakterine kadar (varsa `\n` dâhil) olan kısmı yeni bir string olarak kopyalayıp döndürülecek satırı oluşturur.
3. **`update_stash(stash)`**: Döndürülen satırdan sonra `stash` içinde kalan veriyi yeni bir alana kopyalar, eski `stash` belleğini serbest bırakır (`free`). Kalan veri yoksa `stash` temizlenip `NULL` yapılır.

### Karmaşıklık

- Her satır okuma adımında `read()` sistem çağrısı yalnızca gerekli olduğu kadar (`BUFFER_SIZE` adımlarıyla) çalışır.
- Geçici tampon ve eski `stash` her güncellemede serbest bırakıldığı için bellek kullanımı yalnızca elde tutulan satır ve kalan tampon boyutuyla sınırlıdır.

---

## Resources

- `man 2 read` — düşük seviyeli dosya okuma sistem çağrısı
- `man 3 malloc` / `man 3 free` — dinamik bellek yönetimi
- 42 Norm v4 belgesi — kodlama standardı
- [Tripouille/gnlTester](https://github.com/Tripouille/gnlTester) — otomatik test ve bellek sızıntısı doğrulaması

### Yapay Zekâ (AI) Kullanımı

- Sınır durumların (`BUFFER_SIZE = 1 / 42 / 10000000`, `read() == -1`, `EOF`, sızıntı kontrolleri) incelenmesi, kodun 42 Norm kurallarına göre düzenlenmesi ve bu `README.md` dokümantasyonunun hazırlanmasında destek alınmıştır.
