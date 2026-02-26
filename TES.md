import sqlite3
from datetime import datetime, timedelta
import getpass

# Membuat atau menghubungkan ke database
conn = sqlite3.connect('laporan_solar.db')
cursor = conn.cursor()

# Membuat tabel pengguna (login)
cursor.execute('''
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE,
    password TEXT
)
''')

# Membuat tabel laporan solar
cursor.execute('''
CREATE TABLE IF NOT EXISTS laporan_solar (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tanggal TEXT,
    nomor_mobil TEXT,
    sopir TEXT,
    jumlah_liter REAL,
    keterangan TEXT
)
''')
conn.commit()

# Fungsi untuk registrasi pengguna baru (hanya dijalankan sekali)
def registrasi_user(username, password):
    try:
        cursor.execute('INSERT INTO users (username, password) VALUES (?, ?)', (username, password))
        conn.commit()
        print("User berhasil didaftarkan!")
    except:
        print("Username sudah terdaftar!")

# Fungsi login
def login():
    print("=== LOGIN PT. SEMESTA ALAM KENCANA ===")
    username = input("Username: ")
    password = getpass.getpass("Password: ")
    cursor.execute('SELECT * FROM users WHERE username = ? AND password = ?', (username, password))
    user = cursor.fetchone()
    if user:
        print(f"\nSelamat datang, {username}!\n")
        return True
    else:
        print("Login gagal! Username atau password salah.")
        return False

# Fungsi untuk menambah data pengisian/pemakaian solar
def tambah_laporan(nomor_mobil, sopir, jumlah_liter, keterangan):
    tanggal = datetime.now().strftime("%Y-%m-%d")
    cursor.execute('''
        INSERT INTO laporan_solar (tanggal, nomor_mobil, sopir, jumlah_liter, keterangan)
        VALUES (?, ?, ?, ?, ?)
    ''', (tanggal, nomor_mobil, sopir, jumlah_liter, keterangan))
    conn.commit()
    print("Data pengisian solar berhasil ditambahkan!")

# Fungsi laporan harian
def laporan_harian(tanggal):
    cursor.execute('SELECT * FROM laporan_solar WHERE tanggal = ?', (tanggal,))
    data = cursor.fetchall()
    print(f"\n=== LAPORAN HARIAN ({tanggal}) - PT. SEMESTA ALAM KENCANA ===")
    total_liter = 0
    for row in data:
        print(f"Mobil: {row[2]} | Sopir: {row[3]} | Jumlah: {row[4]} L | Ket: {row[5]}")
        total_liter += row[4]
    print(f"Total Pemakaian Solar: {total_liter} Liter")

# Fungsi laporan mingguan
def laporan_mingguan(tanggal_awal):
    tanggal_awal = datetime.strptime(tanggal_awal, "%Y-%m-%d")
    tanggal_akhir = tanggal_awal + timedelta(days=6)
    cursor.execute('SELECT * FROM laporan_solar WHERE tanggal BETWEEN ? AND ?', 
                   (tanggal_awal.strftime("%Y-%m-%d"), tanggal_akhir.strftime("%Y-%m-%d")))
    data = cursor.fetchall()
    print(f"\n=== LAPORAN MINGGUAN ({tanggal_awal.strftime('%Y-%m-%d')} s.d {tanggal_akhir.strftime('%Y-%m-%d')}) ===")
    total_liter = 0
    for row in data:
        print(f"Tanggal: {row[1]} | Mobil: {row[2]} | Sopir: {row[3]} | Jumlah: {row[4]} L | Ket: {row[5]}")
        total_liter += row[4]
    print(f"Total Pemakaian Solar Mingguan: {total_liter} Liter")

# Fungsi laporan bulanan
def laporan_bulanan(bulan):
    cursor.execute('SELECT * FROM laporan_solar WHERE substr(tanggal, 1, 7) = ?', (bulan,))
    data = cursor.fetchall()
    print(f"\n=== LAPORAN BULANAN ({bulan}) - PT. SEMESTA ALAM KENCANA ===")
    total_liter = 0
    for row in data:
        print(f"Tanggal: {row[1]} | Mobil: {row[2]} | Sopir: {row[3]} | Jumlah: {row[4]} L | Ket: {row[5]}")
        total_liter += row[4]
    print(f"Total Pemakaian Solar Bulanan: {total_liter} Liter")

# ==========================================================
# Jalankan aplikasi
# ==========================================================

# Jalankan ini sekali untuk membuat user admin pertama kali:
# registrasi_user("admin", "12345")

if login():
    while True:
        print("\n=== MENU UTAMA ===")
        print("1. Tambah Laporan")
        print("2. Laporan Harian")
        print("3. Laporan Mingguan")
        print("4. Laporan Bulanan")
        print("5. Keluar")
        pilihan = input("Pilih menu (1-5): ")

        if pilihan == "1":
            nomor_mobil = input("Nomor Mobil: ")
            sopir = input("Nama Sopir: ")
            jumlah_liter = float(input("Jumlah Liter: "))
            keterangan = input("Keterangan: ")
            tambah_laporan(nomor_mobil, sopir, jumlah_liter, keterangan)

        elif pilihan == "2":
            tanggal = input("Masukkan tanggal (YYYY-MM-DD): ")
            laporan_harian(tanggal)

        elif pilihan == "3":
            tanggal_awal = input("Masukkan tanggal awal minggu (YYYY-MM-DD): ")
            laporan_mingguan(tanggal_awal)

        elif pilihan == "4":
            bulan = input("Masukkan bulan (YYYY-MM): ")
            laporan_bulanan(bulan)

        elif pilihan == "5":
            print("Terima kasih telah menggunakan sistem laporan PT. SEMESTA ALAM KENCANA.")
            break

        else:
            print("Pilihan tidak valid, coba lagi.")

conn.close()
