# **INTRODUCTION**
we will be designing a simple scoreboard, which can display scores from0 to 99 (decimal). Henceforth is the synopsis on how to make, The input of our  system consist of a reset signal and controlSignals to increment or decrement the score. The 2-digit decimal count gets
incremented by 1 if the increment signal is true and is decremented by 1 if the decrement signal is true. If increment and decrement are true simultaneously, no action occurs.The current count is displayed on 7-segment displays.

# **WORKING**
his circuit works as follows. There are two states in this finite state machine (FSM). In the initial state (S0), the BCD counter is cleared. The reset counter is also made equal to 0. Essentially, S0 is an initialization state where all the counters are cleared. After the initial start state, the FSM moves to the next state (S1), which is where counting gets done. In this state, in every clock cycle, incrementing or decrementing is done according to the input signals. If reset signal rst arrives, the rstcnt is incremented. If reset count has already reached 4, and reset command is still persisting in the fifth clock cycle, a transition to state S0 is made. If the inc signal is present and dec is not present, the BCD counter is incremented. The notation add1 on the arc on the top-right is used to indicate that the BCD counter is incremented. If the dec signal is present and inc is not present, the BCD counter is decremented. The notation sub1 on the arc on the bottom-right is used to indicate that the BCD counter is decremented. In any cycle that the reset signal is not present, the rstcnt is cleared. If both the inc and dec signals are true, or neither are true, the rest counter (rstcnt) is cleared and the BCD counter is left unchanged.



# **REQUIRED LOGIC PERFORMED FOR BCD ADDITION**

BCD addition is accomplished with adjustment of the sum if the sum is greater than 9. If the current count is less than 9, it is incremented. 
If it is 9, adding 1 results in a 0, but the next digit should be incremented. Similarly, decrementing from 0 is performed by borrowing a 1 from the next higher digit

# **OUTPUT**
![photos of output](https://drive.google.com/drive/folders/1NOPg3oAS9ji9jARV_ZY6I05sBFZ36Pd5?usp=sharing)

