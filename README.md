# ITPM Assignment 1 - Transliteration Accuracy Testing

## 📌 Introduction

මෙම ව්‍යාපෘතිය මගින් **Singlish to Sinhala Transliteration Accuracy Testing** ස්වයංක්‍රීයව සිදු කරයි.  

මෙහිදී **Playwright Automation Tool** භාවිතා කරමින් **https://www.pixelssuite.com/chat-translator** වෙබ් අඩවියේ test cases 50ක් run කර ප්‍රතිඵල **Excel File** එකකට save කරනු ලැබේ.

---

## 🛠 Prerequisites

මෙම script එක run කිරීමට පෙර පහත software install කර තිබිය යුතුය:

- **Python** : Version 3.11 හෝ 3.12  
- **Web Browser** : Google Chrome  

---

## 📥 Installation

අදාළ dependencies install කරගැනීම සඳහා පහත commands run කරන්න.

### 1️⃣ Install Required Python Packages

```bash
pip install playwright openpyxl
2️⃣ Install Playwright Browsers
playwright install
▶️ How to Run

Project folder එක තුළ terminal එක open කර පහත command එක run කරන්න.

python test_automation.py --excel "IT23305328_Test_Cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open

📝 Important Note
--excel parameter එක සඳහා ඔබගේ නිවැරදි Excel file name එක ලබාදෙන්න.
File name rename කරලා නම් command එක update කරන්න.
Test results automatically Excel file එක තුළ save වේ.

👨‍🎓 Author
Name: Muditha Madushanka
Student ID: IT23305328
Institute: SLIIT
