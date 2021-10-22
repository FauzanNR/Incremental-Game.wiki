### Version History

| Time          | Version       | Author        | Changes      |
| ------------- | ------------- | ------------- |------------- |
| Sept 9, 2021  | 0.0           | fauzan        | initial doc  |
| Sept 9, 2021  | 0.1           | fauzan        | membuat design layout, auto collect system   |
| Sept 10, 2021 | 0.2           | fauzan        | menambahkan game manager, button tap coin    |
| Sept 12, 2021 | 0.3           | fauzan        | menambahkan upgrade level, unlock resource, achievement |
| Oct 10, 2021 | 0.4           | fauzan        | Local save progress dengan JSON  |
| Oct 12, 2021 | 0.5           | fauzan        | cloud save progress dengan firebase storage  |


### Table Of Contents
   [**Version History**](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#version-history)<br/>
   [**Table Of Contens**](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#table-of-contents)
1. [**Introduction**](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#1-introduction)
<br/>1.1 [Purpose & Objective](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#11-purpose--objective)
<br/>1.2 [Project Scope](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#12-project-scope)
2. [**Technical Overview**](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#2-technical-overview)
<br/>2.1 [Target System Requirements](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#21-target-system-requirements)
<br/>2.2 [Tools Used](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#22-tools-used)
<br/>2.3. [Engines & Middleware](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#23-engines--middleware)
<br/>2.4. [File Format](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#24-file-format)
<br/>2.5. [Technical Code](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#25-technical-code)
3. [**Technical Feature**](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#3-technical-feature)
<br/>3.1 [Tap to CollectFeature](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#31-tap-to-collect-feature)
<br/>3.1.1 [Implementation - coin tap area](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#311-implementation---coin-tap-area)
<br/>3.1.2 [Selected Implementation](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#312-selected-implementation)
<br/>3.2 [Unlock Achivement Feature ](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#32-unlock-achivement-feature)
<br/>3.2.1 [Implementation - OnClick Unlock and Pop-up achivement](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#321-implementation---onclick-unlock-and-pop-up-achivement)
<br/>3.2.2 [Implementation - onclick unlock achivement](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#322-implementation---onclick-unlock-achivement)
<br/>3.2.3 [Selected Implementation](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#323-selected-implementation)
<br/>3.3 [Auto collect](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#33-auto-collect)
<br/>3.3.1 [Implementation - Collect every second](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#331-implementation---collect-every-second)
<br/>3.3.2 [Selected Implementation](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#332-selected-implementation)
<br/>3.4 [save progress](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#34-save-progress)
<br/>3.4.1 [Implementation - save to local](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#341-implementation---save-to-local)
<br/>3.4.2 [Implementation - save to cloud](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#341-implementation---save-to-cloud)
<br/>3.4.3 [Implementation - save to local & cloud](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#343-implementation---save-to-local--cloud)
<br/>3.4.5 [selected Implementation](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#345-selected-implementation)

4. [**Technical Design**](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#4-technical-design)
<br/>4.1 [Class Diagram](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#41-class-diagram)
<br/>4.2 [Activity Diagram](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#42-activity-diagram)
5. [**Administrative Data**](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#5-administrative-data)
<br/>5.1 [Firebase](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#51-firebase)
6. [**Reusable Codes**](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#6-reusable-codes)
7. [**Other Notes**](https://github.com/FauzanNR/Incremental-Game/wiki/Technical-Design-Document-Incremental-Game#7-other-notes)

## 1 Introduction
Incremental game adalah game hyper casual dimana player diminta untuk menggunkan resource yang ada untuk dilipat gandakan dan mendapatkan achievement

### 1.1 Purpose & Objective
Target pasar dari incremental game adalah player casual maupun hyper casual terutama player yang memiliki waktu sempit untuk bermain game. Objective dari game ini adalah untuk mengunmpulkan coin sebanyak-banyaknya.

### 1.2 Project Scope
Game ini akan mengimplementasikan fitur sebgai berikut:
* Collect coin
* Unlock resources
* Upgrade level
* Save progress local and cloud(firebase storage)

## 2 Technical Overview
### 2.1 Target System Requirements
* Android : API level 16/Jelly Bean, 1GB RAM, 480×800
* Windows: Windows 7, 1GB RAM, 1280x768
* Linux: Ubuntu 2018, 1GB RAM, 1280x768

### 2.2 Tools Used
| User          | Tool          | Use        |
| ------------- | ------------- | ------------- |
| Programmer    | Unity v2018.3.3f | Engine      |
| Programmer    | Java JDK v8  |  Java compiler  |
| Programmer    | Android SDK Tools v26.1.1 | android compiler  |
| Programmer    | Android NDK Tools vr16b | android compiler  |
| Programmer    | Linux Standalone unity module  |  Linux compiler  |
| Programmer    | Windows Standalone unity module  |  Windows compiler  |


### 2.3 Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity game engine. Physics dalam game menggunakan fitur Physics2D.

### 2.4 File Format
| Assets          | Format          | Use        |
| ------------- | ------------- | ------------- |
| Code          | .cs(C#)       | game code script|
| Sprite        | .png          | Image sprite and icon|
| Sound         | .wav          | game SFX   |

### 2.5 Technical Code
| Type          | Description |
| ------------- | ------------- |
| Platform      | android, Linux, windows |
| Programming Language | C# |



## 3 Technical Feature


### 3.1 Tap to Collect Feature
Player mengetuk coin untuk menambah jumlah koin
#### 3.1.1 Implementation - coin tap area
game object coin akan di berikan function OnPointerDown yang dapat menerima input tap player
#### 3.1.2 Selected Implementation
Game object diberikan OnPointerDown function

### 3.2 Unlock Achivement Feature
Player membuka achivement berdasarkan jumlah coin yang mereka punya
#### 3.2.1 Implementation - onclick unlock and Pop-up achivement
game object button memanggil pop-up animation ketika unlock achivement
#### 3.2.2 Implementation - onclick unlock achivement
game object button akan membuka achivement setelah di click
#### 3.2.3 Selected implementation
game object button menggunkan onclick an pop animation


### 3.3 Auto collect
coin player akan bertambah tiap detik
#### 3.3.1 Implementation - Collect every second
setiap detik coin plyar akan bertambah dengan menambahkan Time.deltaTime pada game manager untuk menghitung detik.
#### 3.3.2 Selected Implementation
coin akan bertambah tiap detik dengan menghitung delta time


### 3.4 save progress
Menyimpan data progress player kedalam storage agar dapat di load kembali setelah keluar
#### 3.4.1 Implementation - save to local
membuat static class yang menyimpan data progress player dan di convert menjadi JSON dan di simpan di PlayerPreferences
#### 3.4.2 Implementation - save to cloud
membuat static class yang menyimpan data progress player dan di convert menjadi JSON dan di upload ke firebase-firestorage
#### 3.4.3 Implementation - save to local & cloud
membuat static class yang menyimpan data progress player dan di convert menjadi JSON di simpan di PlayerPreferences kemudian di upload ke firebase-firestorage setiap 5 detik
#### 3.4.5 selected Implementation
menyimpan data progress player ke local dan cloud storage

## 4 Technical Design
### 4.1 Class Diagram
![](https://github.com/FauzanNR/Incremental-Game/blob/main/wiki_data/ClassDiagram1.png)
### 4.2 Activity Diagram
![](https://github.com/FauzanNR/Incremental-Game/blob/main/wiki_data/activitydig.png)
## 5 Administrative Data
### 5.1 Firebase
Item	|   Value      |   Note|
| ------------- | ------------- | ------------- | 
| Google account   | fauzannur.fnr@gmail.com | |
|username | fauzanbase| dummy data |
|password | fauzanbase| dummy data |
## 6 Reusable Codes
* TapText.cs : Digunakan untuk menampilkan teks ketika player meng-klik coin.
* AnalysisManager.cs : Digunakan untuk menganalisis game dan para player yang sedang online.
## 7 Other Notes
Wiki ini di tujukan untuk dokumentasi incremental game dan juga sebagai tugas Study Independent Bidang pengembangan game Agate Academy