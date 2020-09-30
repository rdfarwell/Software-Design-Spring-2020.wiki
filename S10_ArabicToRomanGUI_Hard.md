[Home](Home)

# Problem Statement

Convert numbers in both directions, using only two text areas. You cannot assume input Roman numerals are properly formed and must validate them (“XXXX” would be invalid, as “40” should be “XL”). In addition, as the user types in either text area, the equivalent number in the other text area should be updated in real time as each key is pressed.

You may assume that the user will only type valid digits (Arabic), valid Roman numeral characters, or <back-­‐space>.

Your conversion must comply with the rules of “modern” Roman Numerals. See http://en.wikipedia.org/wiki/Roman_numerals for more information.

Your program needs to handle the positive integers between 1 and 3999, using only the symbols I, V, X, L, C, D, and M. Your conversion function may NOT consist simply of a table look‐up of 3999 different character strings.

# User Documentation

There are two text fields that the user can interact with. One is labeled Arabic Numeral and the other Roman Numeral. The User can enter text into either field and the other field will display the converted numeral type. The entry from either field must fall between 1 and 3999. If the entry is out of range or does not follow standard Roman Numeral conventions, both text fields will turn red and the text box that is currently displaying the converted numeral will become blank.

# Developer Documentation

The program consists of a main class `ArabicRomanConversion` that creates a GUI object of class `ConversionGUI`. The GUI contains two text fields that also act as outputs. If an entry is invalid, the text boxes will turn red.

Inputs to the Arabic Numeral field are passed to `ArabicToRoman.arabicCheck` and `ArabicToRoman.aToR`. The first method checks if the Arabic entry is a valid integer and is inbetween 1 and 3999. The second method converts the Arabic Numeral into a Roman Numeral.

Inputs to the Roman Numeral field are passed to `RomanToArabic.romanCheck` and `RomanToArabic.rToA`. The first method checks if the Roman Numeral entry is a valid Roman Numeral that follows the proper conventions. The second method converts the Roman Numeral into an Arabic Numeral.

### UML Diagram

![UML Diagram](https://raw.githubusercontent.com/rdfarwell/Software-Design-Spring-2020/master/oral_exam1/S10_ArabicToRomanGUI_Hard/ArabicToRomanGUI_Hard_UML_Diagram.png)

# Source Code

[Source Code](https://github.com/rdfarwell/Software-Design-Spring-2020/tree/master/oral_exam1/S10_ArabicToRomanGUI_Hard/src)