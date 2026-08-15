### Version 1.0.0 (Major Update & Refactoring)
* **SDK-Style Project:** Migrasi dari *legacy* `.csproj` ke format SDK-style modern.
* **Multi-Targeting:** Sekarang mendukung penuh `.NET Framework 4.5`, `.NET Framework 4.7.2`, dan `.NET 8.0-windows` dalam satu *codebase*.
* **Best Practices Refactoring:** 
  * Enkapsulasi variabel menjadi *private* dan menggunakan *overrides* bawaan WinForms (`OnMouseEnter`, `OnLeave`, dll) untuk stabilitas event.
  * Implementasi `[DefaultValue]` pada properti untuk mencegah pembengkakan kode di file `Form.Designer.cs`.
* **Toolbox Icons:** Penambahan atribut `[ToolboxBitmap]` agar kontrol memiliki ikon yang proper di Visual Studio Toolbox.
* **IntelliSense Ready:** Penambahan XML Documentation (`/// <summary>`) pada properti publik untuk memudahkan panduan *coding*.
* **NuGet Ready:** Konfigurasi *packaging* bawaan, cukup jalankan `dotnet pack` untuk mem-build paket `.nupkg`.
* **ATextBox Update:** Penghapusan logika *hardcoded* `warningLabel` yang berbahaya bagi arsitektur UI; diganti dengan eksposur properti standar yang siap divalidasi menggunakan `ErrorProvider`.


Updated November 28, 2018
Version 0.0.6
+ Bug fix
+ New Control, CheckedBox set color for Checked and unChecked state
+ New Demo Project for better understanding how to use

Updated August 20, 2018
Version 0.0.5
+ Bug fix
+ update default unfocused color to SystemColor.Controls

Updated August 17, 2018 Version 0.0.3
* Adding label timer control
* Adding button component, changed color when mouse enter or leave the button

Updated August 15, 2018 Version 0.0.2
* Update target to .Net Framework 4.7.1
* Setting version number

Updated August 13, 2018 Version 0.0.1
* Setting textbox backcolor and textcolor when focus or lost focused from properties