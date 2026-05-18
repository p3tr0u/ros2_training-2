ROS Training Project
=====
This project allows the user to rotate a motor in order to move forward or backwards. It is spam proof by forcing a delay between inputs (inputs given during movement are ignored).

# How to compile:
Clone entire directory, then cd to it and type: <pre><b>. build.sh</b></pre> 

# How to run:
Open 3 different terminals. Run the following commands on each one:
<pre><b>ros2 run controller controller</b></pre>
<pre><b>ros2 run input_handler input_handler</b></pre>
<pre><b>ros2 run motor_handler motor_handler</b></pre>

You shall give your input on the terminal where you ran **controller**.
Type 1 to move forward and 2 to move backwards.
Watch the output on all 3 terminals. Try to spam inputs.
