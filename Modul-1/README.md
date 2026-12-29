def jumlahkan(*args):
    total = 0
    for angka in args:
        total += angka
    return total

# Meminta jumlah bilangan yang akan dimasukkan
jumlah_bilangan = int(input("Masukkan jumlah bilangan yang akan dijumlahkan: "))

# Inisialisasi list untuk menyimpan bilangan
bilangan = []

# Meminta pengguna memasukkan bilangan secara berurutan
for i in range(1, jumlah_bilangan + 1):
    bilangan.append(int(input("Masukkan bilangan ke-{} yang akan dijumlahkan: ".format(i))))

# Memanggil fungsi jumlahkan dengan menggunakan *bilangan
hasil_jumlah = jumlahkan(*bilangan)

# Menampilkan hasil jumlah
print("Hasil penjumlahan:", hasil_jumlah)
def jumlahkan(*args):
    total = 0
    for angka in args:
        total += angka
    return total

# Meminta input dari pengguna
input_bilangan = input("Masukkan bilangan yang akan dijumlahkan (pisahkan dengan spasi): ")

# Membagi input menjadi daftar bilangan
bilangan = [int(x) for x in input_bilangan.split()]

# Memanggil fungsi jumlahkan dengan menggunakan *bilangan
hasil_jumlah = jumlahkan(*bilangan)

# Menampilkan hasil jumlah
print("Hasil penjumlahan:", hasil_jumlah)
# membuat Fungsi 
def cetak_teks():
    print("Selamat Belajar Python")

#memanggil Fungsi 
cetak_teks()
# membuat Fungsi hitung luas persegi
def hitung_luas_persegipanjang(panjang, lebar): 
    luas = (panjang * lebar) 
    return luas

# memanggil Fungsi 
print("Luas Persgi Panjang 1 = ", hitung_luas_persegipanjang(10, 8))
print("Luas Persgi Panjang 2 = ", hitung_luas_persegipanjang(lebar=2, panjang=8))
# membuat variabel global 
nama = "Adi Muhamad" 
umur = 35 

def tampil(): 
    # ini variabel lokal 
    nama = "Muhamad Debian" 
    umur = 13 

    # mengakses variabel lokal 
    print('\ncetak variabel lokal') 
    print("Nama: %s" % nama) 
    print("Umur: %s" % umur) 

# mengakses variabel global 
print('cetak variabel global') 
print("Nama: %s" % nama) 
print("Umur: %s" % umur) 

# memanggil fungsi tampil() 
tampil()
# Variabel global
global_var = "Ini adalah variabel global"

def fungsi():
    # Variabel lokal
    local_var = "Ini adalah variabel lokal"
    print(local_var)  # Mencetak variabel lokal

    # Jika kita mencoba mencetak variabel global di dalam fungsi
    # yang juga memiliki variabel lokal dengan nama yang sama
    # maka yang diakses adalah variabel lokal
    print(global_var)  # Mencetak variabel global

# Memanggil fungsi
fungsi()

# Jika kita mencoba mengakses variabel lokal di luar fungsi,
# akan menghasilkan error karena variabel lokal hanya berlaku
# di dalam fungsi tempat mereka didefinisikan
# print(local_var)  # Ini akan menghasilkan error
# membuat Fungsi hitung luas persegi
def hitung_luas_persegipanjang(panjang, lebar): 
    luas = (panjang * lebar) 
    print("Luas Persgi Panjang = ", luas)

# memanggil Fungsi 
hitung_luas_persegipanjang(10,8) 
hitung_luas_persegipanjang(2,8)
# Membuat fungsi untuk menjumlahkan bilangan random
def jumlahkan(*args):
    total = 0
    for angka in args:
        total += angka
    return total

# Contoh pemanggilan fungsi
print(jumlahkan(1, 2, 3, 4, 5))  # Output: 15
print(jumlahkan(10, 20, 30))      # Output: 60
print(jumlahkan(2, 4, 6, 8, 10))  # Output: 30
# membuat Fungsi hitung luas persegi
def hitung_luas_persegipanjang(panjang, lebar): 
    luas = (panjang * lebar) 
    print("Luas Persgi Panjang = ", luas)

# memanggil Fungsi 
hitung_luas_persegipanjang(panjang=10, lebar=8) 
hitung_luas_persegipanjang(lebar=2, panjang=8)
# Membuat Fungsi
def salam_pagi(nama):
    print("Halo!!!") 
    print("Selamat Pagi", nama) 
    print("Apa Kabarmu Hari Ini.?") 
    print("Halo!!!") 
print("Selamat Pagi Adi") 
print("Apa Kabarmu Hari Ini") 

print("Halo!!!") 
print("Selamat Pagi Debian") 
print("Apa Kabarmu Hari Ini") 

print("Halo!!!") 
print("Selamat Pagi Bilal") 
print("Apa Kabarmu Hari Ini")

print("Halo!!!") 
print("Selamat Pagi Java") 
print("Apa Kabarmu Hari Ini") 

# Memanggil Fungsi
salam_pagi("Adi")
salam_pagi("Debian")
salam_pagi("Bilal")
salam_pagi("Java")


