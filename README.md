# Python Try/Except (Istisnoli holatlar) - 15 ta Masala

## TRY/EXCEPT MASALALARI (1-15)

1. Foydalanuvchidan son kiritishini so'rang. Agar matn kiritsa, xatolikni ushlab "Iltimos, son kiriting!" xabarini ko'rsating.

2. Ikki sonni bo'lish amalini bajaring. Agar 0 ga bo'linsa, xatolikni ushlab "Nolga bo'lib bo'lmaydi!" xabarini chiqaring.

3. Ro'yxat va indeks berilgan. Ushbu indeksdagi elementni ekranga chiqaring. Agar indeks xato bo'lsa, "Bunday indeks mavjud emas!" deb xabar bering.

4. Lug'atdan kalit bo'yicha qiymat oling. Agar kalit topilmasa, "Kalit topilmadi!" xabarini ko'rsating.

5. String ni butun songa aylantiruvchi dastur yozing. Agar aylantirib bo'lmasa, "Bu matnni songa aylantirib bo'lmaydi!" deb xabar bering.

6. Foydalanuvchidan ikkita son olib, birinchisini ikkinchisiga bo'ling. Barcha mumkin bo'lgan xatolarni ushlab qo'ying (matn kiritish, nolga bo'lish).

7. Ro'yxatdan element o'chirish dasturi yozing. Agar element topilmasa, "Bunday element yo'q!" deb xabar bering.

8. Foydalanuvchidan yoshni kiriting va uni tekshiring (0 dan katta, 150 dan kichik). Agar son emas yoki chegaradan tashqari bo'lsa, xatolik qaytaring.

9. Matnni raqamga aylantiring va uning kvadratini hisoblang. Har qanday xatolikni ushlab, mos xabar ko'rsating.

10. Tuple dan elementga murojaat qiling. Agar indeks chegaradan chiqsa, "Indeks chegaradan tashqarida!" xabarini bering.

11. Ikki sonning darajasini hisoblang (a**b). Agar natija juda katta bo'lsa (OverflowError), "Natija juda katta!" deb xabar bering.

12. Foydalanuvchidan 1 dan 7 gacha raqam so'rang (hafta kuni). Agar boshqa son kiritsa, ValueError ko'rsatib, qayta kiritishni so'rang.

13. List comprehension ichida xatolik yuz berishi mumkin bo'lgan dastur yozing va uni try/except bilan qo'riqlang.

14. String metodlaridan birini ishlatayotganda (masalan, split, replace) xatolik bo'lishi mumkin. Buni ushlab qo'ying.

15. Multiple except bloklari ishlatib dastur yozing: ValueError, ZeroDivisionError va Exception uchun har xil xabarlar ko'rsating.

---

**Eslatma:** Try/except ishlatishda asosiy maqsad - dasturni to'xtamasligini ta'minlash va foydalanuvchiga tushunarli xabar berish. Har doim aniq xatolik turini ushlashga harakat qiling (Exception emas, ValueError, ZeroDivisionError va boshqalar).

**Oddiy misol:**
```
try:
    son = int(input("Son kiriting: "))
    natija = 100 / son
    print(f"Natija: {natija}")
except ValueError:
    print("Iltimos, faqat son kiriting!")
except ZeroDivisionError:
    print("Nolga bo'lib bo'lmaydi!")
```
