# Git ve GitHub Arasındaki Fark

## Nerede karşılaştım?

Bu kavramlarla üniversite bölümüm sayesinde karşılaştım. Bilgisayar Mühendisliğine Giriş dersi sayesinde bu kavramları derinlemesine inceleme fırsatım oldu. Bu iki kavramın kullanım amaçlarını ve aralarındaki farkları inceledim. 

## Ne öğrendim?

Git'in dosyalar üzerinde yapılan değişiklikleri takip eden bir sürüm kontrol sistemi olduğunu öğrendim. GitHub ise Git depolarını internet ortamında saklamaya ve paylaşmaya yarayan bir platformdur.Git internet bağlantısı olmadan da kullanılabilir. GitHub sayesinde farklı kişiler aynı proje üzerinde birlikte çalışabilir.

## Örnek

1.Git ile yerel depo oluşturma:
```
mkdir my_project
cd my_project
git init
```
2.Değişiklik yapma
```
echo "print('Hello World')" > hello.py
git add hello.py
git commit -m "Initial commit"
```
3.GitHub'da yeni depo oluşturma:
```
git branch -M main
git remote add origin https://github.com/username/my_project.git
git push -u origin main
```
## Kaynak

[Tuncer KARAARSLAN - GitHub](https://github.com/TuncerKARAARSLAN-VB)
