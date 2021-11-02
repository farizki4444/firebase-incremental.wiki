
Technical Design Document

 [Incremental Game]





















 
Content version history

|Time	|Ver	|Author	|Changes/improvement|
| ----- | ----- | ------- | ------- |
| 03/10/2021 |0.1 | farizki hermawan| push |
|02/11/2021 |0.1 | farizki hermawan | push update class and activity diagram |
			
			
			


 
Table of Content


Template Version history1


Content version history2


Table of Content3


1Introduction4


2Technical Overview4


2.1Target System Requirements4


2.2Tools Used4


2.3Engines & Middleware5


2.4File Format5


2.5Technical Code5


3Technical Feature5


3.1Feature A5


3.2Feature B6


4Technical Design6


4.1System Architecture6


4.2Class Diagram7


4.3Database Diagram8


5Administrative Data8


5.1Server8


5.2Database8


5.3Other8


6Reusable Codes8


6.1FB Module8


6.2Blablabla Module9


7Other Notes9

 
#1	Introduction


Incremental game merupakan  game incremental (clicker)  dimana player bertujuan untuk mengupgrade setiap  resource yang ada untuk selalu memajukan progress-nya. Di sini digunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player. Dalama game ini pemain diharuskan men tap koin untuk mendapatkan gold . semakin banyak gold player ,semakin besar player mendapatkan achievement..


1.1	Purpose & Objective


Game incremental game ini ditargetkan kepada pemain yang suka melakukan tap untuk mendapat achievement di sela sela kegiatan . game ini bisa dimainkan kapanpun dan dimanapun  karena game ini merupakan game santai. 
Target utama dalam game ini adalah pemain harus men tap koin sebanyak mungkin supaya jumlah gold semakin banyak  sehingga bisa upgrade dan membuka achievement baru dan meningkatkan progress didalam game yang dimainkan.


1.2	Project Scope


Pada game ini akan diimplementasikan fitur-fitur berikut :


•	Bagaimana Menggunakan Canvas UI dan komponennya. 


•	Membuat sistem Auto Collect Resource pada Incremental Game.

 
•	Membuat sebuah Singleton pada script.

 
•	Membuat fungsi Tap tap untuk collect resource beserta angka output yang ditampilkan.

 
•	Mengimplementasi fitur Unlock dan Upgrade Resource. 


•	Memahami cara kerja dan implementasii Achievement dalam  Game.





#2	Technical Overview


2.1	Target System Requirements


Platform/OS: Android 10.0 Api level 29


RAM:512


2.2	Tools Used 


| Users | Tool | Use |
| ----- | ----- | ------- |
| prog | Java sdk | jdk_v1.8.0 and jre_v1.8.0 |
| prog | unity	| Versi 2018.3.3f1 |
| | | |

2.3	Engines & Middleware

Game ini akan dibuat menggunakan unity2d  game  engine. Physics dalam game pun akan  menggunakan fitur Physics2D dari Unity untuk mempermudah pekerjaan.
2.4	File Format

|File type	| Extension	| Description|
| ----- | ----- | ------- |
|asset|	.png |	 Image use in game|
|Code Script	| .cs	| Game script|
		

2.5	Technical Code
2.5.1	Technical specification
|Type	|Description|
| ----- | ----- |
|Platforming	|Android Mobile|
|Programming Language:|	C#|

 

3	Technical Feature


3.1	Penggunaan canvas UI


Pada game  pasti terdapat tampilan Ui untuk menambah kesan yang lebih menarik. Dalam game ini saat tap koin maka akan ada jumlah gold , gold tiap detik dan tampilan tambah koin saat men tap koin di tampilannya.  UI ini digunakan juga dalam menampilkan resource dan achievement dan tampilan info bahwa resource telah terbuka

3.1.1	Implementation   - canvas


Setiap game yang dibuat akan ada UI didalamnya. UI ini awalnya akan ada  canvas yang didalamnya diberi image,button,scroll bar, panel  untuk menampilkan apa yang akan ditampilkan didalam game seperti jumlah gold, achievement, keterangan tap tiap second dan lainnya.

3.1.2	Solution 2


Membuat script untuk mensimulasikan UI seperti canvas ,button dan panel  agar bisa muncul dalam kondisi tertentu serta menambahkan script tersebut ke objek yang akan dimunculkan. Misal achievement selanjutnya akan muncul jika  achievement sebelumnya telah dibuka

3.1.3	Selected Implementation


Canvas  akan digunakan untuk mensimulasikan  tampilan yang akan muncul di game. Canvas akan menjadi wadah untuk button, image , panel, dan lainnya untuk muncul ditampilan . dalam canvas , scale dapat mengikuti  ukuran size yang telah ditentukan  supaya tampilan ui sesuai dengan platform dan tidak aneh saat di build

3.2	Auto collect resource


Pada game ini akan dibuat auto collect resource  yaitu untuk menambahkan gold secara otomatis sesuai jumlah gold/second saat tidak di tap 
3.2.1	Implementation  canvas text  
auto collect resource dapat ditampilkan menggunakan canvas text . canvas text nantinya akan menampung resource yang masuk sehingga jumlah gold bertambah


3.2.2	Solution 2


Membuat script untuk mensimulasikan canvas text agar bisa muncul dalam kondisi tertentu serta menambahkan script tersebut ke objek yang akan dimunculkan. 

3.2.3	Selected Implementation


Canvas  text akan mensimulasikan tampilan gold bertambah untuk mengetahui bahwa auto collect resource berjalan.  Bertambahnya gold akan dibantu dengan script yang telah dibuat dan ditaruh dibagian gold. Dalam canvas text bisa diatur ukuran dan posisi tulisan.


3.3	Upgrade  achievement 


Pada game ini akan dibuat  fitur upgrade achievement dan resource. Upgrade resource ini dapat dilakukan apabila jumlah gold mencukupi . saat resource di upgrade maka setiap koin di tap jumlah koinnya lebih banyak bertambah.


3.3.1	Implementation  canvas image 

 
Upgrade achievement dapat ditampilkan menggunakan canvas image . canvas image nantinya akan menampilkan achievement yang dapat di tap untuk di upgrade


3.3.2	Solution 2


Membuat script untuk mensimulasikan canvas image agar bisa muncul dalam kondisi tertentu serta menambahkan script tersebut ke objek yang akan dimunculkan. 


3.3.3	Selected Implementation


Canvas  image akan mensimulasikan tampilan achievement yang jika di tap akan bertambah levelnya. Tampilan achievement akan dibantu dengan script yang telah dibuat dan ditaruh dibagian achievement pop up. Dalam canvas image bisa diatur warna dan posisinya.


3.4	Unlock resource dan achievement


Pada game ini akan dibuat  fitur unlock achievement dan resource. Unlock  resource ini dapat dilakukan apabila jumlah gold mencukupi . saat resource di unlock  maka setiap koin di tap jumlah koinnya lebih banyak bertambah.


3.4.1	Implementation  canvas image


Unlock resource dan achievement  dapat ditampilkan menggunakan canvas image . canvas image nantinya akan menampilkan achievement yang dapat di tap untuk di buka atau di unlock




3.4.2	Solution 2


Membuat script untuk mensimulasikan canvas image agar bisa muncul dalam kondisi tertentu serta menambahkan script tersebut ke objek yang akan dimunculkan. 

3.4.3	Selected Implementation


Canvas  image akan mensimulasikan tampilan achievement yang jika di tap akan muncul achievement lain dan achievement yang di klik akan terbuka. Tampilan achievement akan dibantu dengan script yang telah dibuat dan ditaruh dibagian achievement pop up. Dalam canvas image bisa diatur warna dan posisinya.




4	Technical Design


4.1	Class Diagram


![](https://github.com/farizki4444/firebase-incremental/blob/main/class%20diagram%20TDD%20INCREMENTAL.drawio.png)# 

 
4.2	Activity Diagram


![](https://github.com/farizki4444/firebase-incremental/blob/main/activity%20diagram%20incremental%20game%20ch%209.drawio.png)



5	Administrative Data


5.1	

| item | value | note |
| ----- | ----- | ------- |
| firebase account | hermawanfarizki4444@gmail.com | akun gmail firebase | 
| domain name | https://console.firebase.google.com/project/dilo-incrementalgame-a6279/storage/dilo-incrementalgame-a6279.appspot.com/files| domain akses storage firebase|
|username | farizki4444 | username firebase |
|password | farizki1234 |password firebase |

6	Reusable Codes


6.1.1	Description


di dalam modul ini berisi mengenai gameplay dari game incremental.  dalam game ini  banyak fitur seperti kontrol achievement, pengaturan tap tap ,pengaturan achievement dan penambahan gold. didalamnya terdapat script game manager.cs untuk mengatur game. 



6.1.2	How to Use


dalam game ini pemain akan melakukan tap tap pada koin yang tersedia. apabila koin telah terkumpul maka pemain  bisa membuka atau upgrade achievement. achievement yang terbuka atau di upgrade akan meningkatkan jumlah koin tiap tap tap. koin juga akan otomatis bertambah saat kita tidak tap koin. 


7	Other Notes




