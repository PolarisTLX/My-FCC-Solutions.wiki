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

Another more compact method:

    function binaryAgent(str) {
  
      var translated;

      translated = str.replace(/\d+./g,translated=>String.fromCharCode('0b'+translated));

      console.log(translated);
      return translated;  
    }
    binaryAgent("YOUR BINARY STRING GOES HERE");
    