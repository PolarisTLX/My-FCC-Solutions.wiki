Given a positive integer num, return the sum of all odd Fibonacci numbers that are less than or equal to num.

The first two numbers in the Fibonacci sequence are 1 and 1. Every additional number in the sequence is the sum of the two previous numbers. The first six numbers of the Fibonacci sequence are 1, 1, 2, 3, 5 and 8.

For example, sumFibs(10) should return 10 because all odd Fibonacci numbers less than 10 are 1, 1, 3, and 5.

    function sumFibs(num) {
      var fibNum1 = 0;
      var fibNum2 = 1;
      var fibNum3 = 0;
      var fibNumF = 1;
  
      while (fibNum3 <= num){    
        if (fibNum3 % 2 !==0){   //only add to fibNumF is the latest number is odd.
           fibNumF += fibNum3;    //to account for the first 2 numbers in Fibonacci are 1 and 1.
           console.log(fibNumF);
        }
        fibNum3 = fibNum1 + fibNum2;
        fibNum1 = fibNum2;
        fibNum2 = fibNum3;
        //console.log(fibNum3);   
    
      }
      return fibNumF;
    }

    sumFibs(4);