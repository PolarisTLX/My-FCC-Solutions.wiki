DIFFICULTY: (at this point) 1/5. Just a bit tedious. 

There is likely some efficiency gains to be made where the code repeats, but because the transition from 100-20-10-5-1 etc is not a algorithm, this would make it much more difficult.

TASK:
Design a cash register drawer function checkCashRegister() that accepts purchase price as the first argument (price), payment as the second argument (cash), and cash-in-drawer (cid) as the third argument.

cid is a 2D array listing available currency.

Return the string "Insufficient Funds" if cash-in-drawer is less than the change due. Return the string "Closed" if cash-in-drawer is equal to the change due.

Otherwise, return change in coin and bills, sorted in highest to lowest order.

    function checkCashRegister(price, cash, cid) {
      var change;
 
      //console.log(cid[0][1]);
  
      var totalReg = 0;
      
      for (i=8; i > -1; i--){
        totalReg += cid[i][1];
      }
      totalReg = Number(totalReg).toFixed(2);  //forces the number to be only 2 decimal places. 
      
      var change = cash-price.toFixed(2);
      console.log("Change is = "+ change.toFixed(2));
      
      if (change > totalReg){
        console.log("Insufficient Funds");
        return "Insufficient Funds";
      }
      if (change == totalReg){
        console.log("Closed");
        return "Closed";
      }
      
      var returned = [];
      
      
        if (change > 100){
          if (cid[8][1] > 0){
            returned.push(["ONE HUNDRED", 100.00]);        
            cid[8][1] -= 100;
            change -= 100;
            var afterFirstDem = Number(change / 100).toFixed(0);
            for (j=1; j < afterFirstDem+1; j++){
              if (afterFirstDem > 0 && cid[8][1] > 0 && change >= 100){
                returned[returned.length-1][1] += 100;
                cid[8][1] -= 100;
                change -= 100;
              }
            }       
          }
        }
        if (change > 20){
          if (cid[7][1] > 0){
            returned.push(["TWENTY", 20.00]);        
            cid[7][1] -= 20;
            change -= 20;
            var afterFirstDem = Number(change / 20).toFixed(0);
            for (j=1; j < afterFirstDem+1; j++){
              if (afterFirstDem > 0 && cid[7][1] > 0 && change >= 20){
                returned[returned.length-1][1] += 20;
                cid[7][1] -= 20;
                change -= 20;
              }
            }       
          }
        }
        if (change > 10){
          if (cid[6][1] > 0){
            returned.push(["TEN", 10.00]);        
            cid[6][1] -= 10;
            change -= 10;
            var afterFirstDem = Number(change / 10).toFixed(0);
            for (j=1; j < afterFirstDem+1; j++){
              if (afterFirstDem > 0 && cid[6][1] > 0 && change >= 10){
                returned[returned.length-1][1] += 10;
                cid[6][1] -= 10;
                change -= 10;
              }
            }       
          }
        }  
        if (change > 5){
          if (cid[5][1] > 0){
            returned.push(["FIVE", 5.00]);        
            cid[5][1] -= 5;
            change -= 5;
            var afterFirstDem = Number(change / 5).toFixed(0);
            for (j=1; j < afterFirstDem+1; j++){
              if (afterFirstDem > 0 && cid[5][1] > 0 && change >= 5){
                returned[returned.length-1][1] += 5;
                cid[5][1] -= 5;
                change -= 5;
              }
            }       
          }
        }  
        if (change > 1){
          if (cid[4][1] > 0){
            returned.push(["ONE", 1.00]);        
            cid[4][1] -= 1;
            change -= 1;
            var afterFirstDem = Number(change / 1).toFixed(0);
            for (j=1; j < afterFirstDem+1; j++){
              if (afterFirstDem > 0 && cid[4][1] > 0 && change >= 1){
                returned[returned.length-1][1] += 1;
                cid[4][1] -= 1;
                change -= 1;
              }
            }       
          }
        }    
        if (change > 0.25){
          if (cid[3][1] > 0){
            returned.push(["QUARTER", 0.25]);        
            cid[3][1] -= 0.25;
            change -= 0.25;
            var afterFirstDem = Number(change / 0.25).toFixed(0);
             for (j=1; j < afterFirstDem+1; j++){
              if (afterFirstDem > 0 && cid[3][1] > 0 && change >= 0.25){
                returned[returned.length-1][1] += 0.25;
                cid[3][1] -= 0.25;
                change -= 0.25;
              }
            }       
          }
        }    
        if (change > 0.10){
          if (cid[2][1] > 0){
            returned.push(["DIME", 0.10]);        
            cid[2][1] -= 0.10;
            change -= 0.10;
            var afterFirstDem = Number(change / 0.10).toFixed(0);
            for (j=1; j < afterFirstDem+1; j++){
              if (afterFirstDem > 0 && cid[2][1] > 0 && change >= 0.10){
                returned[returned.length-1][1] += 0.10;
                cid[2][1] -= 0.10;
                change -= 0.10;
              }
            }       
          }
        }    
        if (change > 0.05){
          if (cid[1][1] > 0){
            returned.push(["NICKEL", 0.05]);        
            cid[1][1] -= 0.05;
            change -= 0.05;
            var afterFirstDem = Number(change / 0.05).toFixed(0);
            for (j=1; j < afterFirstDem+1; j++){
              if (afterFirstDem > 0 && cid[1][1] > 0 && change >= 0.05){
                returned[returned.length-1][1] += 0.05;
                cid[1][1] -= 0.05;
                change -= 0.05;
              }
            }       
          }
        }    
        if (change > 0.01){
          if (cid[0][1] > 0){
            returned.push(["PENNY", 0.01]);        
            cid[0][1] -= 0.01;
            change -= 0.01;
            var afterFirstDem = Number(change / 0.01).toFixed(0);
            for (j=1; j < afterFirstDem+1; j++){
              if (afterFirstDem > 0 && cid[0][1] > 0 && change >= 0){
                returned[returned.length-1][1] += 0.01;
                cid[0][1] -= 0.01;
                change -= 0.01;
              }
            }       
          }
        } 
  
    console.log(change);
    console.log(returned); 
    if (change > 0){
        console.log("Insufficient Funds");
        return "Insufficient Funds";
    }

    return returned;
    }

    // Example cash-in-drawer array:
    // [["PENNY", 1.01],
    // ["NICKEL", 2.05],
    // ["DIME", 3.10],
    // ["QUARTER", 4.25],
    // ["ONE", 90.00],
    // ["FIVE", 55.00],
    // ["TEN", 20.00],
    // ["TWENTY", 60.00],
    // ["ONE HUNDRED", 100.00]]

    checkCashRegister(3.26, 100.00, [["PENNY", 1.01], ["NICKEL", 2.05], ["DIME", 3.10], ["QUARTER", 4.25], ["ONE", 90.00], ["FIVE", 55.00], ["TEN", 20.00], ["TWENTY", 60.00], ["ONE HUNDRED", 100.00]]);