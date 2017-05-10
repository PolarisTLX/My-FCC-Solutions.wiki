DIFFICULTY = 2/5  (for the first section).  resetting noMatch to true in the right place was a bit tricky.
DIFFICULTY = 4/5 (for the last section) dealing with sorting the array alphabetically.

TASK:  
Compare and update the inventory stored in a 2D array against a second 2D array of a fresh delivery. Update the current existing inventory item quantities (in arr1). If an item cannot be found, add the new item and quantity into the inventory array. The returned inventory array should be in alphabetical order by item.

    function updateInventory(arr1, arr2) {

    var noMatch = true;
  
      for (i=0; i< arr2.length; i++){
        for (j=0; j< arr1.length; j++){
          if (arr2[i][1] === arr1[j][1]){
            arr1[j][0] += arr2[i][0];
            noMatch = false;
          }
        }
        if (noMatch === true){  //apparently the "=== true" is not needed here
          arr1.push(arr2[i]);      
        }
        noMatch = true;  //placing this line properly was tricky
      } 
  
    console.log(arr1);

    //arr1.sort();  //this was the tricky part, this would work except for also moving the first entry to the end for some reason.
  
    arr1.sort(function (a, b) {  
      return a[1].localeCompare(b[1]);
    });  
    //arr1.sort((a,b)=> a[1].localeCompare(b[1]));  //this also works
  
    console.log(arr1);
    return arr1;
    }

    // Example inventory lists
    var curInv = [
        [21, "Bowling Ball"],
        [2, "Dirty Sock"],
        [1, "Hair Pin"],
        [5, "Microphone"]
    ];
    
    var newInv = [
        [2, "Hair Pin"],
        [3, "Half-Eaten Apple"],
        [67, "Bowling Ball"],
        [7, "Toothpaste"]
    ];

    updateInventory(curInv, newInv);