This is one of those weird challenges where you have to look through an array that has objects/dictionaries with keys: values in it.

Task: Check if the predicate (second argument) is truthy on all elements of a collection (first argument).
truthy = not false or null or undefined.

Difficulty = 3/5, due to the fact that this is a considerably abstract concept / function for me.

    function truthCheck(collection, pre) {
      return collection.every(function(arbitrary){
      //this is going to run this test on each of the objects we've called arbitrary (did not want to think that "obj" or "object" was a special key word required). 
      //If passes the test, this every mothed will return true If one fails it returns false.
        console.log(arbitrary[pre]);
        return arbitrary[pre];
      });
    }

    truthCheck([{"user": "Tinky-Winky", "sex": "male"}, {"user": "Dipsy", "sex": "male"}, {"user": "Laa-Laa", "sex": "female"}, {"user": "Po", "sex": "female"}], "sex");
    //this example should return true as each item has a key = sex and each key has a valid "truthy" value.

truthCheck([{"name": "Pete", "onBoat": true}, {"name": "Repeat", "onBoat": true}, {"name": "FastFoward", "onBoat": null}], "onBoat")
 
should return false due to onBoat = null, which is not "truthy"