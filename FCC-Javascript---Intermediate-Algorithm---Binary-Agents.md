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

    binaryAgent("01000001 01110010 01100101 01101110 00100111 01110100 00100000 01100010 01101111 01101110 01100110 01101001 01110010 01100101 01110011 00100000 01100110 01110101 01101110 00100001 00111111");
    //returns "Aren't bonfires fun!?"