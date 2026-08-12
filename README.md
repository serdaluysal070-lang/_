// Sistemi basitçe kapatır.
// Derlenmiş yürütülebilir dosyayı başlangıç dizinine yerleştirin
// (%appdata%\Microsoft\Windows\Start Menu\Programs\Startup)
// WindowsOS'un bir parçası. Ve şeytan ol!
// Dikkat: Bu işlem, bilgisayarın açılmasını engelleyecektir.
// Sorunu çözmek için bilgisayarı güvenli modda açıp dosyayı kaldırabilirsiniz.
// Başlangıç dizininden çalıştırılabilir dosya.

#include <stdlib.h>

ana(){
    sistem("kapat -s");
} 