Introduction

Welcome to our code repository of this year's FTC game FirstResQ. We are FTC team 3543 Titan Robotics Club of International School in Bellevue, Washington. This is our first year using Git Hub to host our code repository. In previous years, we maintained our repositories using Mercurial on a private server. Our source code is completely open. You are welcome to browse around and even encouraged to utilize our library in your own code.

History

Our library was first created in season 2010 Hot Shot! The functionalities of the library have been growing every year. It was first developed for RobotC. This year, the library is ported to Java. We have a similar library for FRC also using Java. Since FTC has switched to Java this year, it is logical that we combined our FRC and FTC libraries into a single library such that our students can easily transition from FTC to FRC without incurring steep learning curve of a different platform and environment.

Architecture

The library is architected in such a way that the classes/methods are almost identical on both FRC and FTC platforms. The library consists of three separate libraries: Trclib, Hallib and Ftclib.

Trclib (Titan Robotics Club Library) contains classes that are platform independent. The code in this library is identical on both FRC and FTC.

Hallib (Hardware Abstraction Layer Library) contains classes that can be used by Trclib or by the competition code directly. It provides the same classes to both FRC and FTC but the implementation is platform dependent (i.e. there is a Hallib for FRC and a different Hallib for FTC).

Ftclib contains FTC specific classes. It should only be used by the FTC competition code. Since the code in Ftclib is FTC specific, it is guaranteed that code in Trclib will not use it. However, Hallib can use classes in Ftclib in rare occasions.

Features

Our library provides a framework that makes writing robot code extremely easy. It contains the following support:
- Generic drive base that supports 2-motor/4-motor arcade/tank/mecanum/swerve drive
- Generic PID control
- PID controlled drive
- PID controlled motor that can be used in mechanisms such as elevator and arm
- Events, used in conjunction with the state machine to advance states in autonomous mode
- Analog trigger provides notification when an analog sensor crosses a given threshold
- Digital trigger provides notification when a digital input changes state
- Input filters can be used to filter noise in analog sensors
- Timer provides notification when a set time has expired
- Software integrating gyro
- Servo that can be one or two physical servos combined (useful in driving something heavy) or continuous servo with limit switches. It also supports scales in degrees instead of mysterious numbers such as -1.0, 0.5, 1.0, 127, 255.
- Dashboard
- Debug logging
- Gamepad
- Menu
- State machine
- Cooperative multi-tasking scheduler

One of the major features of this library is the support of cooperative multi-tasking. In writing robot code, one of the main challenge is to handle multiple tasks concurrently. For example, driving the robot around while moving other appendages and reacting to external sensors. In general, simple robot code usually do only one thing at a time. If the code is driving the robot around, it won't allow the operator to operate the appendages nor will it pay attention to sensor readings. With the advent of preemptive multi-tasking support in the underlying OS, it is possible to write robot code to handle simultaneous tasks. But writing preemptive multi-tasking code can be tricky. One has to understand resource contention and synchronization between tasks. One must be able to deal with locking/unlocking resources for atomic access and sending messages between tasks for synchronization. This involves advanced concepts taught in computer science classes in college. In order to make it easier to multi-task, our library supports cooperative multi-tasking. It means our library uses only one thread to multi-task. This eliminates resource contention and the need for synchronization. All tasks are executed sequentially in a round robin fashion. The only caveat is that each task must not hog the CPU and must return as soon as possible. This means a cooperative multi-tasking task must not have any wait loops or wait statements. In other words, the code can only examine the environment (e.g. reading sensors), make some decisions, perform some actions and return. If the code needs to wait for something to happen and the condition is not met, it should just remember the state and return. In the next round, it will retrieve the remembered state so it will examine the condition again. If the condition is finally met, it will perform some action and return. This is the core concept of cooperative multi-tasking. Our library makes this easier by providing a cooperative multi-tasking scheduler and support for state machine.

FtcOpMode

This class implements the cooperative multi-tasking scheduler. It extends LinearOpMode. Instead of extending OpMode or LinearOpMode, your opmode code should extend FtcOpMode. By extending FtcOpMode, your code must implement the following methods:
    public void robotInit();
    public void startMode();
    public void stopMode();
    public void runPeriodic();
    public void runContinuous();

robotInit() method will be called one time after the "Init" button on the Driver Station is pressed. Typically, this is where you create the various sensors, motors and subsystems. This is probably where you would do sensor calibration as well.

startMode() method will be called one time after the "Play" button on the Driver Station is pressed. Typically, this is where you initialize the robot preparing for the start of competition. For example, you may want to move the servos to some starting positions although it could also be done in robotInit if you want to do it earlier.

stopMode() method will be called one time after opModeIsActive() returns false. Typically, this is where you put code to stop the robot and turn things off.

runPeriodic() method will be called periodically at an interval of approximately 20 msec. The 20 msec interval is not guaranteed because it depends on how long your code or other tasks are executing. This is where your main code should live.
In TeleOp mode, your code should execute the following sequence for each subsystem:
    read gamepad analog inputs
    do some calculation and make some decisions
    perform some actions such as driving some motors or servos
Note: You don't put code that read any gamepad buttons in the runPeriodic() method. Gamepad buttons are handled by the notification callback method gamepadButtonEvent().
In Autonomous mode, you should break down your autonomous strategy into a sequence of action steps and use a state machine to execute each step. The state machine allows you to execute an action without waiting for its completion and then return. Instead, you start the action. Set it up so that the completion of the action will signal an event which will advance the state machine to the next state automatically.

runContinuous() method will be called periodically as fast as each Hardware cycle, typically at 10 msec interval. You should only put code in this method in the rare occasions that require higher frequency processing usually for increased accuracy.

gamepadButtonEvent() method will be called whenever a gamepad button is pressed or released. This method will pass you the parameters specifying which gamepad, what button and whether it is a pressed or released event. Typically, your opmode class extending FtcOpMode should implement the FtcGamepad.ButtonHandler interface which will provide the gamepadButtonEvent() method.

... to be continued ...
