Abstract concept. Difficulty (at this time) = 3.5/5. Would have had a very hard time solving this myself.

Task: Create a function that sums two arguments together. If only one argument is provided, then return a function that expects one argument and returns the sum.

For example, addTogether(2, 3) should return 5, and addTogether(2) should return a function.

Calling this returned function with a single argument will then return the sum:

var sumTwoAnd = addTogether(2);

sumTwoAnd(3) returns 5.



If either argument isn't a valid number, return undefined.

    function addTogether() {
      //create an array that slices our arguments (2,3) on each param
      var params = [].slice.call(arguments);
      console.log(params);
      //Check if EVERY PARAM PART is a number or something else
      if(!params.every(function(index){
        return typeof index === 'number';
      })){
        return undefined;
      }
  
      //if array has two values (length = 2), done, so simply add them together
      if (params.length === 2){
        console.log( params[0] + params[1]);
        return params[0] + params[1];
      }
      else {  //if there is only 1 value, then need to store it
        //var firstValue = params[0];  //there was actually no need to store the first value
        //recursion, store a function that will take a second value and using recursion will call itself to add the 2 values
        var addOneMore = function(secondValue){      
          return addTogether(params[0], secondValue);  //originally  params[0] was firstValue but not needed
        };
        console.log(addOneMore);
        return addOneMore;    
      }  
      //returns the value of above else code
      console.log(params);
      return params;
    }

    addTogether(2,3);