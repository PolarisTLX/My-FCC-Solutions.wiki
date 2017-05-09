DIFFICULTY: 4.5/5  
Due to having not completely understood the intricacies of the challenge at first and having to retrospectively alter the code.  Otherwise 4.0/5.  Very intricate nuances and nested loops.

TASK:   
Create a function that takes two or more arrays and returns an array of the symmetric difference (△ or ⊕) of the provided arrays.

Given two sets (for example set A = {1, 2, 3} and set B = {2, 3, 4}), the mathematical term "symmetric difference" of two sets is the set of elements which are in either of the two sets, but not in both (A △ B = C = {1, 4}). For every additional symmetric difference you take (say on a set D = {2, 3}), you should get the set with elements which are in either of the two the sets but not both (C △ D = {1, 4} △ {2, 3} = {1, 2, 3, 4}).

    function sym(args) {
  
      //the trick here is the code word "arguments", which is a list of each args passed to the function
  
      //add every single number from each array into 1 array. BUT NEED TO REMOVE DUPLICATES FROM THE ORIGINAL ARRAYS FIRST!!!  
  
      var combinedArr = [];
      var arr1 = [];  
 
       	for (i=0; i<2;  i++){
     	  for (j=0; j<arguments[i].length; j++){               
            if ( arr1.indexOf(arguments[i][j]) == -1){
       	    arr1.push(arguments[i][j]);           
            }        
    	  }
          for (p=0; p< arr1.length; p++){
          combinedArr.push(arr1[p]);
          }     
        arr1 = [];     //have to reset arr1 to be blank to function as intended when looping through again
  	}
      console.log(combinedArr);   //working
  
      //look for values that don't have duplicates by checking if the first index occurence (.indexOf()), is the same as the least indexed occurence (lastIndexOf()), and push those values to the final array.
      var finalArr = [];  

      for (i=0; i< combinedArr.length; i++){
    	var value = combinedArr[i];
    
    	if (combinedArr.indexOf(value) == combinedArr.lastIndexOf(value)){
          finalArr.push(value);
    	}
      }
      console.log("first reduced combined =" +"[ "+finalArr+" ]");  //woprking
  
      var nextArr = [];
      var arr2 = []; 
      for (k=2; k < arguments.length; k++){
        for (m=0; m < arguments[k].length; m++){ 
          if (arr2.indexOf(arguments[k][m]) == -1){
      	    arr2.push(arguments[k][m]);           
          }
        }
        //console.log(arr2);
        for (q=0; q< arr2.length; q++){
          finalArr.push(arr2[q]);
        }     
        arr2 = [];  //have to reset arr2 to be blank to function as intended when looping through again

      console.log("With next array added = "+"[ "+finalArr+" ]");
      for (s=0; s<finalArr.length; s++){
        var value2 = finalArr[s];        
        
        if(finalArr.indexOf(value2) == finalArr.lastIndexOf(value2)){
          nextArr.push(value2);
        }          
      } 
      console.log("Reduced again = " +"[ "+nextArr+" ]");
      finalArr = nextArr;
      nextArr = [];   //have to reset nextArr to be blank to function as intended when looping through again
    }

    console.log(finalArr);
    return finalArr;
    }
    sym([1, 2, 5], [2, 3, 5], [3, 4, 5]);

sym([1, 2, 5], [2, 3, 5], [3, 4, 5]) should return [1, 4, 5]
sym([1, 1, 2, 5], [2, 2, 3, 5], [3, 4, 5, 5]) should return [1, 4, 5].