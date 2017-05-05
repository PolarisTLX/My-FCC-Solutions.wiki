I was pleased that, though I needed to find an example of how it was solved elsewhere (which used .shift), I was then able to make my modify my original different solution to make it work.

    function dropElements(arr, func) {
  
      var begin = 0;

      for (i=0; i< arr.length; i++){
        if (func(arr[i])){   //if this is true, just stop incrementing "begin" right there
          break;
        }
        else {     // else, increment "begin" so that the returned slice starts 1 index further down
          begin++;
        }
      }  
  
      return arr.slice(begin);
    }


dropElements([1, 2, 3], function(n) {return n < 3; });