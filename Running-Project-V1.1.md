## 1st: Download project dari Release v1.1

Berikut linknya: https://github.com/tinytrickz-official/avcnc/releases/tag/v1.1

<img src="https://github.com/user-attachments/assets/52eb64e2-12f9-4d3a-b63b-c18339c283ad" width="700" />

## Next step ikuti step dari 2nd s/d 8th [lihat disini](https://github.com/tinytrickz-official/avcnc/wiki/Running-Project-V1.0#2nd-setup)

## 9th: Tambahkan Field pada Table User

Sebelumnya setelah kita berhasil melakukan migrasi pada step sebelumnya, 

![Screenshot 2025-01-01 at 00 57 37](https://github.com/user-attachments/assets/2dac59f6-b28a-4946-b43d-13f5b8bfcec6)

Disini kita perlu menambahkan migration tambahan untuk field-field yang kita perlukan, yakni `role_access` & `nrp`

```.sh
~$ php artisan make:migration add_nrp_to_users_table --table=users
~$ php artisan make:migration add_role_access_to_users_table --table=users
```

![Screenshot 2025-01-01 at 01 07 08](https://github.com/user-attachments/assets/3f34147b-a713-4467-940f-9997b9c99f97)

Pada `role_access` kita isikan seperti berikut


```.php
. . . . . . . .
    public function up(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->enum('role_access', ['teamlead', 'engineer', 'qc'])->after('email')->nullable(false);
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropColumn('role_access');
        });
    }
. . . . . . . .
```

Kemudian pada `nrp` kita isikan seperti berikut

```.php
. . . . . . . .
    public function up(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->string('nrp', length: 255)->after('id')->nullable(false);
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropColumn('nrp');
        });
    }
. . . . . . . .
```

Jika sudah lakukan miration dengan prosedur bisa langsung command `php artisan migrate` atau per file seperti berikut

```.sh
~$ php artisan migrate --path=/database/migrations/2024_12_31_180607_add_role_access_to_users_table.php

   INFO  Running migrations.  

  2024_12_31_180607_add_role_access_to_users_table ....................................... 33.91ms DONE
```
dan lakukan jg pada file `nrp`
```.sh
php artisan migrate --path=/database/migrations/2024_12_31_180614_add_nrp_to_users_table.php        

   INFO  Running migrations.  

  2024_12_31_180614_add_nrp_to_users_table ............................................... 13.23ms DONE
```
Jika sudah pada struktur table akan didapati seperti berikut

![Screenshot 2025-01-01 at 01 17 29](https://github.com/user-attachments/assets/f321b95d-90a6-4625-aa4c-abce8cd75142)

Jika sudah lanjut ke step berikutnya

## 10th: Menambahkan Data dengan Tinker

Kenapa kita menambahkan data ke database dengan `tinker`, alasannya karna inputan register kita belum memenuhi kebutuhan dari field yang harus kita isi pada table, karna kita ada penambahan field baru yang sudah kita lakukan sebelumnya


<img src="https://github.com/user-attachments/assets/b84bdf55-4d5b-4db1-91f8-33ef8ed0018e" width="850" />

```.sh
php artisan tinker
Psy Shell v0.12.6 (PHP 8.2.24 — cli) by Justin Hileman
> 
```

Kemudian ketikkan seperti command berikut

```.sh
> User::create([
. 'name' => 'Asep Septiadi',
. 'email' => 'asep@gmail.com',
. 'password' => bcrypt('12345678'),
. 'role_access' => 'teamlead',
. 'nrp' => '9001819',
. ]);
[!] Aliasing 'User' to 'App\Models\User' for this Tinker session.
= App\Models\User {#5304
    name: "Asep Septiadi",
    email: "asep@gmail.com",
    #password: "$2y$12$XlEduKVU0vAV1xzoac/iAe7lJuEX7D/Db39acdLkhtumZqkcgLZ.m",
    role_access: "teamlead",
    nrp: "9001819",
    updated_at: "2024-12-31 18:22:53",
    created_at: "2024-12-31 18:22:53",
    id: 1,
  }

> 
```

Bisa kita cek di database, data sudah berhasil kita tambahkan

![Screenshot 2025-01-01 at 01 23 29](https://github.com/user-attachments/assets/9e67e039-07d2-423b-a56d-47c4e5f93d72)

Lanjutkan dengan melakukan login ke dalam sistem

https://github.com/user-attachments/assets/3e23325e-0986-40b3-bc76-7cfa0e252db3

Done