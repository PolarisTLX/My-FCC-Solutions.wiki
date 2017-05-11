DIFFICULTY: 5/5.  This has by far been the most difficult of all the challenges thus far. you basically have to accept that one guy found an algorithm for this and re-creating that algorithm (Heap's algorithm) is quite challenging and really just not worth it. Just take the algorithm from the web and make it work for this.

TASK:  
Return the number of total permutations of the provided string that don't have repeated consecutive letters. Assume that all characters in the provided string are each unique.

For example, aab should return 2 because it has 6 total permutations (aab, aab, aba, aba, baa, baa), but only 2 of them (aba and aba) don't have the same letter (in this case a) repeating.

    function permAlone(str) {

      var arr = str.split('');
      var counter = 0;  //this is instead of using array.length everywhere?
  
      function swap (a,b){
        var tempSpot = arr[a];   //tempsot b/c need a 3rd spot to be able to complete a swap of the ones we actually care about without over-writing one of them.
        arr[a] = arr[b];
        arr[b] = tempSpot;
      }
  
      function generate(n){  //n is number of items we are dealing with, which is the length of the array arr.length
        if (n ===1 && !/([a-z])\1+/.test(arr.join(''))){ //this n===1  is to escape the function and stop infinite loop.      and the regex (explained below) has a ! in front because we not occurances WITHOUT repeating letters.  .test is looking for that string, which is a joined permutation every run through, because it needs to be a string for the regex and .test to work.
        counter++;  //could also instead push arr.join('') to an array which would hold all the permutations (only the ones that pass the test) and print those, then just return that array's length
        }
        else {
          for(var i=0; i !== n; i++){  //just i=0; seems to not work here, weird.
            generate(n-1);  //unsure why n-1, for the next one?
            swap(n % 2 ? 0 : i, n-1);  //short hand for if/else n is even
          }
        }        
      }
  
      generate(arr.length);
      return counter;
    }
    permAlone('aab');