TASK:
Return true if the passed string is a valid US phone number.
Difficulty: 1/5 , mostly a lot of RegEx practice. A lot of tiny details one at a time, otherwise kind of fun.

Challenge details:

The user may fill out the form field any way they choose as long as it is a valid US number. The following are examples of valid formats for US numbers (refer to the tests below for other variants):

555-555-5555

(555)555-5555

(555) 555-5555

555 555 5555

5555555555

1 555 555 5555

For this challenge you will be presented with a string such as 800-692-7753 or 8oo-six427676;laskdjf. Your job is to validate or reject the US phone number based on any combination of the formats provided above. The area code is required. If the country code is provided, you must confirm that the country code is 1. Return true if the string is a valid US phone number; otherwise return false.





    function telephoneCheck(str) {
      console.log(str);
      var result = true;
  
      //First: check if original str has any charaters that are not 0-9 or (, ). 
      //Could do this  /[ !@#$%^&*()_+\-=\[\]{};':"\\|,.<>\/?]/    but there are so many possible non-valid characters
      //Easiest to just create a string that removes all 0-9, (, ), - and spaces. If there is anything left, it is a non valid character, and thus return false
      var whatIsLeft = str.replace(/[0-9() -]/g,'');
      //console.log("whatIsLeft:" + whatIsLeft);
  
      if (whatIsLeft.length !== 0){
        result = false;
      }
  
  
      //Second: if the first character of original str is not a 0-9 or ( or ), return false
      //console.log(/^[0-9()]/.test(str));
      if (/^[0-9()]/.test(str) === false){
        result = false; 
      }

  
      //Third: if the number provided is not 10 or 11 digits long, return false    
      var onlyDigits = str.replace(/[^0-9]/g,'');
      // [0-9] would remove anything from 0-9,  [^0-9] will anything that is NOT 0-9
      //g means check the whole string for more than one occurence
      //,'' means replace it with nothing (thus just remove it)
  
      //console.log(onlyDigits);
      //console.log(onlyDigits.length);  
      if (onlyDigits.length > 11 || onlyDigits.length < 10){
        result = false;
      } 
  
      //Fourth: if the number provided is 11 digits, and the first digit is not "1", return false
      if (onlyDigits.length == 11 && /^1/.test(onlyDigits) === false){
        result = false; 
      } 
  
  
      //Fifth: If a ( or ) is used, there must 2 of them, or none at all, or return false
      var onlyParenth = str.replace(/[^\(\)]/g,'');
      console.log(onlyParenth);
      console.log(onlyParenth.length);
      if (!(onlyParenth.length === 0 || onlyParenth.length == 2)){    //if(!(a || b))  means neither a nor b
        result = false;
      }
  
      //Sixth:  If a () is used, it muts be (ddd), or return false
      if (onlyParenth.length == 2){
        if (/\(\d{3}\)/.test(str) === false){
          result = false;
        }
      }
      // \( is for the opening (,   \) is for the closing) 
      //x{n}	Matches exactly n occurrences of the preceding item x.
 
  
      console.log(result);
      return result;  
    }

    telephoneCheck("555-(555)-5555");

Some source material:

var str = 'hello world!';
var result = /^hello/.test(str);
console.log(result); // true


var format = /[ !@#$%^&*()_+\-=\[\]{};':"\\|,.<>\/?]/;
              ^                                    ^   
document.write(format.test("My@string-with(some%text)") + "<br/>");
document.write(format.test("My string with spaces") + "<br/>");
document.write(format.test("MyStringContainingNoSpecialChars"));

The anchors (like ^ start of string/line, $ end od string/line and \b word boundaries) can restrict matches at specific places in a string. When using ^ the regex engine checks if the next subpattern appears right at the start of the string (or line if /m modifier is declared in the regex). Same case with $: the preceding subpattern should match right at the end of the string.

In your case, you want to check the existence of the special character from the set anywhere in the string. Even if it is only one, you want to return false. Thus, you should remove the anchors, and the quantifier *. The * quantifier would match even an empty string, thus we must remove it in order to actually check for the presence of at least 1 special character (actually, without any quantifiers we check for exactly one occurrence, same as if we were using {1} limiting quantifier).