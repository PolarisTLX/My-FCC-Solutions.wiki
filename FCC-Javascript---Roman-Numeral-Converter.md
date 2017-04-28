**Javascript Challenge: Convert the given number into a roman numeral.**

Here is the code I came up with that works. It is written to work up until 3999. But could easily be expanded to go as high as one likes, you just need to get the Roman symbols for 5,000, 10,000, 50,000 ETC.

**>>>CODE<<<**

    function convertToRoman(num) {`

    var newArray = [];

    //5000 
    var symbol_5000 = num % 5000;
    if (symbol_5000 < 4000 && symbol_5000 > 900){ 
      for (i=1000; i < symbol_5000+1; i +=1000){ newArray.push("M"); } } 
    if (symbol_5000 >= 4000 && symbol_10000 < 9000){ newArray.push("M?"); }//not used above 4000

    // 1000 
    var symbol_1000 = num % 1000;
    if (symbol_1000 >= 500 && symbol_1000 < 900){ newArray.push("D"); }
    if (symbol_1000 >= 900) { newArray.push("CM"); }

    //500 
    var symbol_500 = num % 500;
    if (symbol_500 < 400 && symbol_500 > 90){ 
      for (i=100; i < symbol_500+1; i +=100){ newArray.push("C"); } }
    if (symbol_500 >= 400 && symbol_1000 < 900){ newArray.push("CD"); }

    // 100 
    var symbol_100 = num % 100;
    if (symbol_100 >= 50 && symbol_100 < 90){ newArray.push("L"); }
    if (symbol_100 >= 90) { newArray.push("XC"); }

    //50 
    var symbol_50 = num % 50;
    if (symbol_50 < 40 && symbol_50 > 9){ 
      for (i=10; i < symbol_50+1; i +=10){ newArray.push("X"); } } 
    if (symbol_50 >= 40 && symbol_100 < 90){ newArray.push("XL"); }

    //10 
    var symbol_10 = num % 10;
    if (symbol_10 >= 5 && symbol_10 < 9){ newArray.push("V"); } 
    if (symbol_10 >= 9) { newArray.push("IX"); }

    //5 
    var symbol_5 = num % 5; if (symbol_5 < 4){ 
      for (i=0; i < symbol_5; i++){ newArray.push("I"); } }
    if (symbol_10 == 4){ newArray.push("IV"); }

    //final code
    finalArray = newArray.join(""); 
    console.log(finalArray); 
    return finalArray; }

    //test with this line 
    convertToRoman(99);

**>>>END-CODE<<<**

I then found a more efficient solution by Quincy Larson himself here: https://github.com/freeCodeCamp/freeCodeCamp/wiki/Algorithm-Roman-Numeral-Converter. 
I like the "basic" solution provided much more than the "intermediate" solution provided.
