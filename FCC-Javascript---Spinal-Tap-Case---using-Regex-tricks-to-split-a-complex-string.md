
    function spinalCase(str) {
  
      var strArr = str.split(/(?=[A-Z])|-| |_/);
      // regex method to split the string: everything must be within /   /.  (?=[A-Z]) is to do so at each cap letter, ?= is to unclude the letter rather than remove it. "|-| " is to split at hyphens or spaces.
  
      console.log(strArr);
  
      var strJoin = strArr.join("-");
      console.log(strJoin);
  
      var strFinal = strJoin.toLowerCase();
      console.log(strFinal);
  
      return strFinal;

    }

    spinalCase('AllThe-small Things');

    //spinalCase("thisIsSpinalTap") should return "this-is-spinal-tap".
    //spinalCase("AllThe-small Things") should return "all-the-small-things".
    //spinalCase("The_Andy_Griffith_Show") should return "the-andy-griffith-show".