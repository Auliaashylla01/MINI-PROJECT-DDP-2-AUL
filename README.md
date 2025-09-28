# MINI PROJECT DDP 2 AUL
MINPRO 2 AUL   

                Sistem Pengelolaan Jadwal Ruangan Kampus bagian C Gedung Baru Fakultas Teknik Universitas Mulawarman     
Sistem Pengelolaan Jadwal Ruangan Kampus Bagian C Gedung Baru Fakultas Teknik Universitas Mulawarman (FT Unmul) merupakan aplikasi sederhana yang dibuat untuk mempermudah pengelolaan dan pengecekan jadwal ruangan kuliah maupun seminar, terutama di gedung baru bagian C. Sistem ini dirancang untuk membantu pengguna, baik mahasiswa maupun operator, dalam menyusun penggunaan ruangan secara lebih efektif. Dengan begitu, dapat meminimalisir kemungkinan benturan jadwal, kesalahan pencatatan, atau kesulitan menemukan ruangan yang kosong. Akibatnya, seluruh data jadwal dapat diatur dengan tertib, terstruktur, dan mudah diakses kapan pun melalui tampilan yang mudah dipahami.
Sistem ini menerapkan sistem akses berdasarkan peran pengguna agar keamanan dan fungsi berjalan dengan baik. Ada dua jenis pengguna utama: operator yaitu koordinator ruangan dan mahasiswa sebagai pengguna biasa. Masing-masing peran dilengkapi menu yang sesuai dengan wewenangnya, sehingga operator bisa mengelola data secara menyeluruh, sedangkan mahasiswa lebih terfokus pada kegiatan dasar sehari-hari.    

               Flowchart Sistem Pengelolaan Jadwal Ruangan Kampus bagian C Gedung Baru Fakultas Teknik Universitas Mulawarman    
<img width="1102" height="989" alt="fix sih harusnya ya" src="https://github.com/user-attachments/assets/af7dc426-0870-47a3-8d1a-bd5780344b11" />      

START : Program dimulai   

Proses Login (input username & password)

MENU UTAMA: Sistem menampilkan pilihan menu. Operator memiliki akses ke semua fitur (Tambah, Lihat, Ubah, Hapus Jadwal, Logout), sementara Mahasiswa hanya dapat mengakses Tambah Jadwal, Lihat Jadwal, dan Logout.   

Tambah Jadwal (Create): Menambahkan jadwal ruangan yang ingin di pakai, termasuk input data jadwal baru      

Lihat Jadwal (Read): Menampilkan data seluruh jadwal ruangan atau pada hari dan jam tertentu    

Ubah Jadwal (Update): Mengedit atau memperbarui jadwal ruangan      

Hapus Jadwal (Delete): Menghapus atau mengganti jadwal ruangan apabila ada kondisi tertentu     

pengulangan (Looping) : Yaitu fitur yang di tambahkan setelah output dari kelima fitur utama dengan opsi “Aapakah ingin Kembali ke Menu Utama?” Ya/Tidak. Jika Ya maka sistem akan kembali ke fitur menu utama, jika Tidak sistem akan selesai     

END : Bearkhirnya Program         

													PROGRAM PHYTON SISTEM PENJADWALAN      

```
print ("+===================================================================================================+")

print ("Sistem Pengelolaan Jadwal Ruangan Kampus bagian C Gedung Baru Fakultas Teknik Universitas Mulawarman ")

print ("Nama: Aulia Ashylla Ananda Putri Hariawan")

print ("NIM: 2509116076")

print ("Kelas: Sistem Informasi B'")

print ("+===================================================================================================+")

jadwal_ruangan = [{"ruangan": "C402", "tanggal": "01/08/2025", "jam": "09:30 - 10:30", "kegiatan": "Mata Kuliah Dasar Pemrograman"},
    {"ruangan": "C402", "tanggal": "04/08/2025", "jam": "10:40 - 11:40", "kegiatan": "Mata Kuliah Dasar Pemrograman"},
    {"ruangan": "C402", "tanggal": "05/08/2025", "jam": "13:00 - 15:00", "kegiatan": "Seminar Mata Kuliah"},
    {"ruangan": "C202", "tanggal": "01/08/2025", "jam": "13:00 - 15:00", "kegiatan": "Mata Kuliah Dasar Pemrograman"},
    {"ruangan": "C302", "tanggal": "02/08/2025", "jam": "14:00 - 16:00", "kegiatan": "Seminar Public Speaking"}]


users = {
    "jerry" : {"password" : "hbd123", "role": "Operator"},
    "lara"   : { "password": "nasgorenak", "role" : "Mahasiswa"}

}

def fungsi_login():
    print ("+=================================================+")
    print ("|                LOGIN AKUN                       |")
    print ("+=================================================+")
    try:
        nama_pengguna =str(input ("Username: "))
        kata_sandi = input ("Password: ")
        
        if nama_pengguna in users and users[nama_pengguna]["password"] == kata_sandi:
            peran_pengguna = users[nama_pengguna]["role"]
            print (f"Selamat datang, {nama_pengguna}! Role: {peran_pengguna}")
            return peran_pengguna  
        else:
            print ("Username atau password salah!")
            return None
    except ValueError:
        print ("Tolong masukkan huruf‼️.")
    except KeyboardInterrupt:
        print ("Jangan tekan ctrl C ya!😤")
    except EOFError:
        print("jangan tekan ctrl z ya !😡")

def fungsi_tampilkan_menu(peran_pengguna):
    if peran_pengguna == "Operator":
        daftar_menu = ["Tambah Jadwal", "Lihat Jadwal", "Ubah Jadwal", "Hapus Jadwal", "Logout"]
    else:
        daftar_menu = ["Tambah Jadwal", "Lihat Jadwal", "Logout"]
    
    
    for item_menu in daftar_menu:
        print ("-", item_menu)
    
    return daftar_menu  

def fungsi_tambah_jadwal():
    print ("|       Tambah Jadwal          |")
    try:
        nama_ruangan = input ("ID Ruangan: ")
        tanggal_jadwal = input ("tanggal jadwal (DD/MM/YYYY): ")
        jam_jadwal = input ("jam (HH:MM - HH:MM): ")
        nama_kegiatan = input ("Nama kegiatan: ")

        jadwal_baru = {
            "ruangan": nama_ruangan, 
            "tanggal": tanggal_jadwal,
            "jam": jam_jadwal, 
            "kegiatan": nama_kegiatan}

        jadwal_ruangan.append(jadwal_baru)
        print (" == Data berhasil di tambahkan ==")
        print (f"- Ruangan: {nama_ruangan}")
        print (f"- Tanggal: {tanggal_jadwal}")
        print (f"- Jam: {jam_jadwal}")
        print (f"- Kegiatan: {nama_kegiatan}")
       
        print ("== Jadwal Terbaru (Seluruh Daftar): ==")
        for jadwal in jadwal_ruangan:  
            print (f"- Ruangan: {jadwal['ruangan']}, Tanggal: {jadwal['tanggal']}, Jam: {jadwal['jam']}, Kegiatan: {jadwal['kegiatan']}")
        
    except ValueError:
        print ("Tolong masukkan huruf‼️.")
    except KeyboardInterrupt:
        print ("Jangan tekan ctrl C ya!😤")
    except EOFError:
        print("jangan tekan ctrl z ya !😡")

def fungsi_lihat_jadwal():
    print ("|        Lihat Jadwal          |")
    if jadwal_ruangan == []:  
        print ("Tidak ada jadwal.")
        return

    try:
        pilihan_filter = input ("Apakah ingin menggunakan filter? (Ya/Tidak): ")
       
        if pilihan_filter  == "Ya":
            print ("= Menggunakan Filter =")
            nama_ruangan = input ("ID Ruangan: ")
            tanggal_jadwal = input ("tanggal jadwal (DD/MM/YYYY): ")
            ketemu = False
            for jadwal in jadwal_ruangan:  
                if (jadwal ['ruangan'] == nama_ruangan and 
                jadwal ['tanggal'] == tanggal_jadwal):
                    print("Jadwal Berdasarkan Filter")
                    print(f"- Ruangan : {jadwal['ruangan']}")
                    print(f" - Tanggal : {jadwal['tanggal']}")
                    print(f" - Jam     : {jadwal['jam']}")
                    print(f" - Kegiatan: {jadwal['kegiatan']}")
                    ketemu = True
                    break

                if not ketemu:
                    print ("Jadwal tidak ditemukan berdasarkan ID Ruangan dan Tanggal.")
        
        elif pilihan_filter == "Tidak":
            print ("Seluruh Jadwal Ruangan:")
            for jadwal in jadwal_ruangan:
                print (f"- Ruangan: {jadwal['ruangan']}, Tanggal: {jadwal['tanggal']}, Jam: {jadwal['jam']}, Kegiatan: {jadwal['kegiatan']}")
        else: 
            print ("Input Tidak Valid")
    except ValueError:
        print ("Tolong masukkan huruf‼️.")
    except KeyboardInterrupt:
        print ("Jangan tekan ctrl C ya!😤")
    except EOFError:
        print("jangan tekan ctrl z ya !😡")


def fungsi_ubah_jadwal():
    print ("|        Ubah Jadwal           |")
    if jadwal_ruangan == []:
        print ("Tidak ada jadwal.")
        return
    try:
        nama_ruangan = input ("ID Ruangan: ")
        tanggal_jadwal = input ("tanggal jadwal (DD/MM/YYYY): ")

        ketemu = False
        for jadwal in jadwal_ruangan:  
            if (jadwal["ruangan"] == nama_ruangan and 
                jadwal["tanggal"] == tanggal_jadwal):

                print(f"Jadwal Ruangan berdasarkan ID Ruangan '{nama_ruangan}' tanggal '{tanggal_jadwal}': ")
                print(f"- Ruangan : {jadwal['ruangan']}")
                print(f"- Tanggal : {jadwal['tanggal']}")
                print(f"- Jam     : {jadwal['jam']}")
                print(f"- Kegiatan: {jadwal['kegiatan']}")

                print("= Masukkan data baru =")
                ruangan_baru = input("ID Ruangan baru: ")
                tanggal_baru = input("Tanggal baru (DD/MM/YYYY): ")
                jam_baru = input("Jam baru (HH:MM - HH:MM): ")
                kegiatan_baru = input("Kegiatan baru: ")
                ketemu = True

                
                jadwal["ruangan"] = ruangan_baru or jadwal["ruangan"]
                jadwal["tanggal"] = tanggal_baru or jadwal["tanggal"]
                jadwal["jam"] = jam_baru or jadwal["jam"]
                jadwal["kegiatan"] = kegiatan_baru or jadwal["kegiatan"]

                print("= Jadwal berhasil diubah =")
                print(f"- Ruangan : {jadwal['ruangan']}")
                print(f"- Tanggal : {jadwal['tanggal']}")
                print(f"- Jam     : {jadwal['jam']}")
                print(f"- Kegiatan: {jadwal['kegiatan']}")
                break  
        
        if not ketemu:
            print ("Jadwal tidak ditemukan berdasarkan ID Ruangan dan Tanggal.")
    except ValueError:
        print ("Tolong masukkan huruf‼️.")
    except KeyboardInterrupt:
        print ("Jangan tekan ctrl C ya!😤")
    except EOFError:
        print("jangan tekan ctrl z ya !😡")


def fungsi_hapus_jadwal():
    print ("|        Hapus Jadwal           |")
    if jadwal_ruangan == []:
        print ("Tidak ada jadwal.")
        return
    try:
        nama_ruangan = input ("ID Ruangan: ")
        tanggal_jadwal = input ("tanggal jadwal (DD/MM/YYYY): ")
        jam_jadwal = input ("jam (HH:MM - HH:MM): ")

        ketemu = False
        for jadwal in jadwal_ruangan: 
            if (jadwal["ruangan"] == nama_ruangan and 
                jadwal["tanggal"] == tanggal_jadwal and 
                jadwal["jam"] == jam_jadwal):
                print(f"Jadwal Ruangan berdasarkan ID Ruangan '{nama_ruangan}', tanggal '{tanggal_jadwal}' dan jam '{jam_jadwal}':")
                print(f"- Ruangan: {jadwal['ruangan']}")
                print(f"- Tanggal: {jadwal['tanggal']}")
                print(f"- Jam: {jadwal['jam']}")
                print(f"- Kegiatan: {jadwal['kegiatan']}")

                konfirmasi = input("Yakin hapus? (Ya/Tidak): ")
                if konfirmasi == "Ya":
                    jadwal_ruangan.remove(jadwal)  
                    print("Jadwal berhasil dihapus!")
                ketemu = True
                break  
        
        if not ketemu:
            print ("== Jadwal tidak ditemukan berdasarkan ID Ruangan, Tanggal, dan Jam. ==")
    except ValueError:
        print ("Tolong masukkan huruf‼️.")
    except KeyboardInterrupt:
        print ("Jangan tekan ctrl C ya!😤")
    except EOFError:
        print("jangan tekan ctrl z ya !😡")

peran_pengguna = None

while True:
    if peran_pengguna is None:
        peran_pengguna = fungsi_login()  
        if peran_pengguna is None:
            continue
    
    print ("+=================================================================+")
    print ("|   Menu Utama Sistem Pengelolaan Jadwal Ruangan Kampus bagian C  |")
    print ("+=================================================================+")
    daftar_menu = fungsi_tampilkan_menu(peran_pengguna)

    try:
        menu = input ("Menu Utama: ")

        if menu == "Tambah Jadwal":
                fungsi_tambah_jadwal()

        elif menu == "Lihat Jadwal":
                fungsi_lihat_jadwal()

        elif menu == "Ubah Jadwal" and peran_pengguna == "Operator":
                fungsi_ubah_jadwal()

        elif menu == "Hapus Jadwal" and peran_pengguna == "Operator":
                fungsi_hapus_jadwal()

        elif menu == "Logout":
                print ("+=================================================+")
                print ("|    TERIMAKASIH SUDAH MENGGUNAKAN SISTEM 👋      |")
                print ("+=================================================+")
                peran_pengguna = None
                break
        else:
                print("= INPUT TIDAK VALID =")
                menu_utama = input ("Apakah ingin kembali ke Menu Utama? (Ya/Tidak): ")
                if menu_utama == "Ya":
                    print ("= Kembali ke Menu Utama =")
                    continue
                elif menu_utama == "Tidak":
                    print ("+=================================================+")
                    print ("|    TERIMAKASIH SUDAH MENGGUNAKAN SISTEM 👋      |")
                    print ("+=================================================+")
                    break
                else:
                    print ("+=================================================+")
                    print ("|    TERIMAKASIH SUDAH MENGGUNAKAN SISTEM 👋      |")
                    print ("+=================================================+")
                break 

    except KeyboardInterrupt:
        print ("Jangan tekan ctrl C ya!😤")
        print ("+=================================================+")
        print ("|    TERIMAKASIH SUDAH MENGGUNAKAN SISTEM 👋      |")
        print ("+=================================================+")
        peran_pengguna = None
        break
    except EOFError:
        print("jangan tekan ctrl z ya !😡")
        print ("+=================================================+")
        print ("|    TERIMAKASIH SUDAH MENGGUNAKAN SISTEM 👋      |")
        print ("+=================================================+")
        peran_pengguna = None
        break
```

														OUTPUT PROGRAM    
# Tampilan Awal
<img width="1920" height="1080" alt="MINPRO 2 TAMPILAN AWAL" src="https://github.com/user-attachments/assets/dd5196da-fd50-4021-8d53-d5643b6cb744" /> 

# Login Except Program
<img width="1920" height="1080" alt="LOGIN EXCEPT CTRL C" src="https://github.com/user-attachments/assets/4aa70a98-f5ba-4ff5-9f16-04e677808218" />			
Excecpt CTRL C Login							
<img width="1920" height="1080" alt="LOGIN EXCEPT CTRL Z" src="https://github.com/user-attachments/assets/6074de94-c1c8-4890-93af-9899c1c977e1" />				
Excecpt CTRL Z Login				
<img width="1920" height="1080" alt="LOGIN USN   PW SALAH" src="https://github.com/user-attachments/assets/86c56d89-9382-4e78-9b8b-5dbda444b8d6" />				
Login Tapi Username & Password salah 			

# Operator Program						
<img width="1920" height="1080" alt="LOGIN SEBAGAI OPERATOR" src="https://github.com/user-attachments/assets/dd46a36c-d832-428b-b2f4-bc59392edcae" /> 									  
1. Login Sebagai Operator dengan tampilan menu penuh					
<img width="1920" height="1080" alt="TAMBAH JADWAL OPERATOR" src="https://github.com/user-attachments/assets/857233d0-e124-4498-b128-4c7694a2fc6b" />				
2. Tambah Jadwal Berhaasil				
<img width="1920" height="1080" alt="LIHAT JADWAL OPERATOR FILTER" src="https://github.com/user-attachments/assets/d9aba7e9-40d0-4bd2-b604-9e19457fb9cb" />				
3. Lihat Jadwal Filter Ya				
<img width="1920" height="1080" alt="LIHATJADWAL OPERATOR" src="https://github.com/user-attachments/assets/815c6a05-6f5f-47b7-a2f3-b6baf0f628d7" />								
3.1  Lihat Jadwal Filter Tidak					
<img width="1920" height="1080" alt="LIHATT JADWAL FILTER YA TP SALAH INPUT" src="https://github.com/user-attachments/assets/38866bf0-9c8c-435b-b53d-5f96cdd273f1" />			
3.2 Lihat Jadwal Filter Ya tapi salah input ruangan			
<img width="1920" height="1080" alt="LIHAT JADWAL INPUT GAK VALID BAGIAN FILTER" src="https://github.com/user-attachments/assets/e17a0db0-ba1e-4a2a-8242-508c3960a0aa" />
3.3 Lihat Jadwal salah input bagian filter
<img width="1920" height="1080" alt="UBAH JADWAL OPERATOR BERHASIL" src="https://github.com/user-attachments/assets/4e34167f-dc06-4f0a-b94f-8e8f0342d83b" />					
4. Ubah Jadwal Berhasil								
<img width="1920" height="1080" alt="UBAH JADWAL GAGAL" src="https://github.com/user-attachments/assets/09e9480e-14ab-4975-bc1d-19e40c481348" />
4.1 Ubah Jadwal Gagal, Jadwal yang di input salah					
<img width="1920" height="1080" alt="HAPUS JADWAL OPERATOR BERHASIL" src="https://github.com/user-attachments/assets/2be282bb-e8bc-4238-adf9-010c6dc50a49" />			
6. Hapus Jadwal Berhasil						
<img width="1920" height="1080" alt="HAPUS JADWAL OPERATOR GAGAL" src="https://github.com/user-attachments/assets/314dac85-451a-4381-a988-78962e3abc80" />		
5.1 Hapus Jadwal Gagal, salah input ID ruangan, jam atau tanggal				
<img width="1920" height="1080" alt="LOGOUT OPERATOR" src="https://github.com/user-attachments/assets/4e288112-21fc-43fc-927d-b4cc86a5762f" />			
6. Logout
<img width="1920" height="1080" alt="MENUUTAMA TDK VALID YA" src="https://github.com/user-attachments/assets/d3d8e21e-2c4b-4069-b5a5-20e0623c950f" />			
7. Menu Utama Tidak Valid "Ya"
<img width="1920" height="1080" alt="MENUTAMA TIDAK VLID TDK" src="https://github.com/user-attachments/assets/7c8219d5-4e4c-49d7-b3d4-601534d00049" />				
7.1  Menu Utama Tidak Valid "Tidak"							
<img width="1920" height="1080" alt="MENUUTAMA TDK VALID C" src="https://github.com/user-attachments/assets/def168d0-f1f5-4ceb-8b4e-0f2bb95ef8e3" />				
7.2 Menu Utama Tidak Valid "CTRL C"								
<img width="1920" height="1080" alt="MENU UTAMA TDK VALID Z" src="https://github.com/user-attachments/assets/3d804773-81aa-4653-8e88-27d91379c563" />					
7.3 Menu Utama Tidak Valid "CTRL Z"

# Mahasiswa Program
<img width="1920" height="1080" alt="LOGIN MAHASISWA MINPRO 2" src="https://github.com/user-attachments/assets/6f9f86fc-3270-4dd5-be34-5cf967554a7f" />			
1. Login Sebagai Mahasiswa dengan tampilan 3 menu
<img width="1920" height="1080" alt="TAMBAH JADWAL MAHASISWA MINPRO 2" src="https://github.com/user-attachments/assets/789eefc4-f77c-4cb7-b3ee-178ecb67c785" />			
2. Tambah Jadwal Berhasil
<img width="1920" height="1080" alt="LIHAT JADWAL FILTER" src="https://github.com/user-attachments/assets/5d70e01e-20c2-43dc-9864-7ec62df0c7e7" />				
3. Lihat Jadwal Filter Ya
<img width="1920" height="1080" alt="LIHAT JADWAL MAHASISWA TDK FILTER" src="https://github.com/user-attachments/assets/8a71d322-8ec5-4d22-89fb-20ce053bcb60" />		
3.1  Lihat Jadwal Filter Tidak
<img width="1920" height="1080" alt="LIHATT JADWAL FILTER YA TP SALAH INPUT" src="https://github.com/user-attachments/assets/38866bf0-9c8c-435b-b53d-5f96cdd273f1" />			
3.2 Lihat Jadwal Filter Ya tapi salah input ruangan			
<img width="1920" height="1080" alt="LIHAT JADWAL INPUT GAK VALID BAGIAN FILTER" src="https://github.com/user-attachments/assets/e17a0db0-ba1e-4a2a-8242-508c3960a0aa" />
3.3 Lihat Jadwal salah input bagian filter
<img width="1920" height="1080" alt="LOGOUT MAHASISWA" src="https://github.com/user-attachments/assets/325880a5-5047-4b9e-aee3-f77f85fcff98" />			
4. Logout Mahasiswa
<img width="1920" height="1080" alt="MENU UTAMA MAHSISWA TDK VALID YA" src="https://github.com/user-attachments/assets/0c945b54-e41b-47c0-96f7-2cd87f0cd305" />			
5. Menu Utama Tidak Valid "Ya"
<img width="1920" height="1080" alt="MENU UTAMA TDK VALID TDK" src="https://github.com/user-attachments/assets/cb54602f-10ca-4439-b86d-f9a8d69eae6b" />			
5.1 Menu Utama Tidak Valid "Tidak"
<img width="1920" height="1080" alt="MENU UTAMA MAHASISWA CTRL C" src="https://github.com/user-attachments/assets/dcfe8357-016f-4f03-9403-ef2deec7e48a" />			
5.2 Menu Utama Tidak Valid "CTRL C"
<img width="1920" height="1080" alt="MENU UTAMA MAHASISWA CTRL Z" src="https://github.com/user-attachments/assets/7a342b93-b14d-4725-aed3-10e876dcbe8c" />				
5.3 Menu Utama Tidak Valid "CTRL Z"	

													CONDITIONAL SENTENCE DALAM PROGRAM
  <img width="1332" height="591" alt="CONDITIONAL SENTENCE" src="https://github.com/user-attachments/assets/8a8a89c4-86f6-41ff-8c3e-8d0513e4ccd6" />	
  
  													LIST DALAM PROGRAM
<img width="1814" height="194" alt="LIST" src="https://github.com/user-attachments/assets/a3f92996-04ea-494b-ba5a-790d49b09cb6" />		

													TUPLE DALAM PROGRAM
<img width="1916" height="463" alt="TUPLE" src="https://github.com/user-attachments/assets/b4248a60-18e4-4ebe-b468-419addd61655" />	

													TRY & EXCEPT DALAM PROGRAM
<img width="1919" height="758" alt="TRY   EXCEPT" src="https://github.com/user-attachments/assets/65097eed-9a2a-435a-a693-30092f9cd706" />	

													FOR & RETURN DALAM PROGRAM
<img width="1842" height="149" alt="FOR   RETURN" src="https://github.com/user-attachments/assets/979a5a73-1d3f-4d44-b4a5-ac5fd1c901f2" />

													WHILE TRUE DALAM PROGRAM
<img width="1920" height="1080" alt="WHILE TRUE" src="https://github.com/user-attachments/assets/ca37d067-a2e2-4849-95da-ab6f2f53018e" />	






 







  


	
