# Proton utility headers

Kumpulan header C++ kecil untuk tiga kebutuhan: menyimpan pasangan teks (`rtvar`), menyimpan nilai bertipe (`variant_t` dan `variantlist_t`), serta operasi dasar pada vektor dan persegi panjang.

## Isi repository

| Berkas | Isi |
| --- | --- |
| `rtparam.hpp` | `rtvar`, `rtvar::pair`, `rtvar_opt`, dan `is_number` |
| `variant.hpp` | `variant_t` dan `variantlist_t`; menyertakan `vector.hpp` |
| `vector.hpp` | `vector2_t`, `vector2i_t`, `vector3_t`, dan `rect_t` |

Header dapat disertakan langsung dari program C++. Tidak diperlukan proses build library terpisah. Gunakan compiler dengan dukungan C++11 atau lebih baru.

```cpp
#include "rtparam.hpp"
#include "variant.hpp"

int main() {
    rtvar vars;
    vars.append("name|Ada");

    variant_t value(42);
    return value.get_int32() == 42 ? 0 : 1;
}
```

## `rtvar`: kumpulan pasangan teks

Satu `pair` menyimpan key dan satu atau lebih nilai. Teks serialisasi memakai `|` untuk memisahkan key/nilai dan newline untuk memisahkan pasangan.

```cpp
rtvar vars;
vars.append("name|Ada");
vars.append("position|10|20");

std::string name = vars.get("name");
std::string encoded = vars.serialize();
rtvar decoded = rtvar::parse(encoded);
```

API utama:

- `append(text)` mem-parse satu baris dan menambahkan pasangan.
- `find(key)` mengembalikan pointer ke pasangan pertama dengan key tersebut, atau `nullptr`.
- `get(key)` mengembalikan `m_value` pasangan, atau string kosong jika key tidak ditemukan.
- `set(key, value)` mengubah nilai pertama pada `m_values` pasangan yang ditemukan.
- `remove(key)` menghapus pasangan yang dianggap sama dengan pasangan hasil `find`.
- `valid()` memeriksa bahwa daftar tidak kosong dan pasangan pertama mempunyai nilai.
- `size()` mengembalikan jumlah pasangan.
- `rtvar::parse(text)` dan `serialize()` membaca/menulis format teks di atas.
- `rtvar_opt` hanya menggabungkan teks; `append` menambahkan newline lalu teks yang diberikan.

`pair::parse` menganggap bagian sebelum `|` sebagai key dan bagian sesudahnya sebagai nilai. `m_values` menyimpan nilai per bagian, sedangkan `m_value` menyimpan gabungan nilai dengan pemisah `|`. Input kosong menghasilkan nilai sentinel `[EMPTY]`.

### Validasi angka

`is_number` memeriksa digit desimal dan mengizinkan tanda minus di awal menurut implementasinya. `validate_int` dan `validate_ints` menerapkan aturan yang saat ini ada di kode: keduanya mengembalikan `false` jika key tidak ditemukan atau nilai lolos `is_number`. Karena itu, perilakunya perlu diperiksa sebelum dipakai sebagai validasi bahwa nilai adalah integer.

## `variant_t`: satu nilai bertipe

`variant_t` dapat menyimpan `float`, `std::string`, `vector2_t`, `vector3_t`, `uint32_t`, `int32_t`, atau `rect_t`. `get_type()` mengembalikan tipe saat ini; `set(...)` dan konstruktor mengatur nilainya.

```cpp
variant_t count(int32_t(3));
count += variant_t(int32_t(2));

variant_t label(std::string("score"));
std::string description = label.print();
```

Operator `+`, `-`, `+=`, dan `-=` hanya mengubah nilai jika kedua operand bertipe sama. Penjumlahan string didukung; pengurangan string tidak mengubah nilai. `reset()` mengubah tipe menjadi `TYPE_UNUSED`. Getter non-const menginisialisasi nilai nol hanya ketika tipe masih `TYPE_UNUSED`; pastikan tipe sesuai sebelum membaca getter const.

## `variantlist_t`: daftar parameter dan serialisasi biner

Daftar memiliki kapasitas tetap tujuh parameter (`C_MAX_VARIANT_LIST_PARMS`). Indeks yang dapat digunakan adalah 0 sampai 6. Konstruktor menerima hingga enam nilai; parameter lain dapat diakses melalui `get(index)` atau `operator[](index)`. `size()` menghitung slot yang tipenya bukan `TYPE_UNUSED`.

`get_mem_needed()` menghitung ukuran buffer. `serialize_to_mem(size, data)` menulis data ke buffer yang disediakan atau mengalokasikan buffer baru jika `data == nullptr`.

```cpp
variantlist_t list(variant_t(int32_t(7)), variant_t(std::string("ok")));
uint32_t bytes = 0;
uint8_t* buffer = list.serialize_to_mem(&bytes, nullptr);

variantlist_t copy;
int read = 0;
bool decoded = copy.serialize_from_mem(buffer, &read);
delete[] buffer; // buffer dialokasikan oleh serialize_to_mem
```

Format biner yang ditulis adalah: jumlah slot terpakai (1 byte), lalu untuk setiap slot terpakai indeks (1 byte), tipe (1 byte), dan payload. Payload string berisi panjang `uint32_t` kemudian byte teks; payload tipe numerik/geometri menyalin representasi memori objek. Format tersebut menggunakan urutan byte dan representasi tipe mesin tempat program berjalan.

## Tipe geometri

- `vector2_t` menyimpan dua `float`; menyediakan penjumlahan, pengurangan, dan `distance(x, y)`.
- `vector2i_t` menyimpan dua integer; menyediakan penjumlahan, pengurangan, dan jarak.
- `vector3_t` menyimpan tiga `float`; menyediakan penjumlahan dan pengurangan.
- `rect_t` menyimpan posisi (`m_x`, `m_y`) dan ukuran (`m_w`, `m_h`); menyediakan penjumlahan dan pengurangan komponen.

## Catatan kompatibilitas dan batasan

- `rtvar::set` saat ini memperbarui `m_values[0]`, sedangkan `get` membaca `m_value`. Setelah `set`, nilai yang dibaca dan yang diserialisasi dapat berbeda. Perilaku ini dipertahankan agar optimasi tidak mengubah hasil yang sudah ada.
- `rtvar::pair::operator==` mengakses elemen nilai pertama. Pasangan tanpa nilai tidak aman untuk dibandingkan.
- `get(index)` pada `rtvar` mengembalikan pasangan pertama untuk indeks di luar rentang; akses `variantlist_t` tidak memeriksa rentang indeks.
- `serialize_from_mem` tidak menerima panjang buffer, sehingga pemanggil harus memastikan input lengkap dan terstruktur dengan benar. `serialize_to_mem` juga mengasumsikan buffer yang diberikan cukup besar.
- Representasi biner menyalin payload langsung dari memori; jangan menganggapnya sebagai format lintas arsitektur atau format penyimpanan jangka panjang tanpa lapisan versi/konversi tambahan.
- `find` mengembalikan pointer ke elemen internal `rtvar`. Pointer dapat menjadi tidak valid setelah operasi yang mengubah isi vector, seperti `append` atau `remove`.

## Optimasi yang diterapkan

Perubahan ini menjaga format dan konsep pengolahan data yang sudah ada:

- `rtvar::find` kini membandingkan elemen vector dengan referensi, sehingga pencarian tidak membuat salinan pasangan beserta string dan vector nilainya.
- `rtvar_opt::append` menambahkan newline dan teks secara berurutan, sehingga tidak perlu membentuk string sementara gabungan.
- Header menyertakan deklarasi standar yang dipakai langsung. `is_number` dibuat `inline` agar definisinya aman disertakan dari beberapa berkas translation unit.

Tidak ada benchmark yang disertakan; dampak waktu eksekusi bergantung pada ukuran data dan pola pemanggilan.
