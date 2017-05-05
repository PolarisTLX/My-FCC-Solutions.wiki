Return an English translated sentence of the passed binary string.
Difficulty = 1/5. More than one way to solve it.

    function binaryAgent(str) {
      var splitArr = str.split(" ");
  
      var converted;
      var translated = [];
      var final;
    
      for (i=0; i<splitArr.length; i++){    
        converted = String.fromCharCode('0b'+splitArr[i]);   //0b is needed in binary speak
        translated.push(converted);
      }
  
      final = translated.join("");
      console.log(final);
      return final;  
    }

    binaryAgent("YOUR BINARY STRING GOES HERE");

Another more compact method (but only work in ES6) due to "=>":

    function binaryAgent(str) {
  
      var translated;

      translated = str.replace(/\d+./g,translated=>String.fromCharCode('0b'+translated));
      //regular expression /\d+./g : 
      //"d+." means one or more digits followed by one different character, in this case a space
      //the g flag means search the pattern more than once

      //translated=>String.fromCharCode('0b'+translated)
      //a function here is specified by =>, where the argument (translated) will be the found string (the sequence of digits followed by a space) and the value of the function is what is replaced (in this case, a single character for each binary sequence).

      console.log(translated);
      return translated;  
    }
    binaryAgent("YOUR BINARY STRING GOES HERE");
    