Deci fiti antena. Am scris functiile pentru deplasare la autonom:

Is cateva functii mari si late:

`public void encoderDrive(double speed,double leftInches, double rightInches, double timeoutS)`

Cu functia asta mergi in fata si intorci.
**leftInches** si **rightInchies** sunt valorile pentru cat sa mearga rotile din stanga si din dreapta
Ca sa mergi in fata le dai la ambele valori pozitive si ca sa mergi in fata si negative ca sa mergi in spate
ca sa intorci la una le dai pozitiva si la celalta negativa

`timeoutS`-sa zicem ca se bulesc senzorii de pozitie la motoare. timeoutS ii timpu maxim pe care il aloci actiunii. Dupa ce trec timeoutS secunde motoarele se opresc

`public void straif(double speed,double forwardMovement, double lat,double timeoutS)`

Cu asta poti sa faci ,,straif" (mergi pe laterala tzucale domnu de mechanum)

![](https://supermatefiz.files.wordpress.com/2019/04/1200px-complex_number_illustration.svg_-1.png)

Axa oRe iti reprezinta distanta laterala (lat) parcursa
Axa oIm iti reprezinta distanta din fata (forwardMovementul) parcursa
Linia albastra iti reprezinta traiectoria pe care o sa se miste robotu
Daca va mai amintiti de la mate distanta pe care o sa se miste robotu o sa fie dist=sqrt(lat^2+forwardMovement^2)

`public void cremaliera(double speed, double movement, double timeoutS)`

Asta cred ca e destul de self explanatory, cu funtia asta controlezi cremaliera
Dai la movement miscare pozitiva s-o intinzi, negativa sa o strangi

` public void brat(double speed, double movement, double timeoutS)`
Same shit, pozitiva ridici, negativa cobori


Functiile le chemati in `public void runOpMode()` dupa `waitForStart();`
de exemplu:

`public void runOpMode() {

        /*
         * Initialize the drive system variables.
         * The init() method of the hardware class does all the work here
         */

        // Send telemetry message to signify robot waiting;
        telemetry.addData("Status", "Resetting Encoders");    //
        telemetry.update();

        stanga_f  = hardwareMap.get(DcMotor.class, "stanga_f");
        stanga_s = hardwareMap.get(DcMotor.class, "stanga_s");
        dreapta_f = hardwareMap.get(DcMotor.class,"dreapta_f");
        dreapta_s = hardwareMap.get(DcMotor.class,"dreapta_s");

        motor_brat=hardwareMap.get(DcMotor.class,"motor_brat");
        motor_cremaliera=hardwareMap.get(DcMotor.class,"motor_cremaliera");

        servo_cleste=hardwareMap.get(Servo.class,"servo_cleste");
        servo_gimbal_1=hardwareMap.get(Servo.class,"servo_gimba1");
        servo_gimbal_2=hardwareMap.get(Servo.class,"servo_gimba2");

        servo_cutie=hardwareMap.get(Servo.class,"servo_cutie");

        stanga_f.setMode(DcMotor.RunMode.STOP_AND_RESET_ENCODER);
        stanga_s.setMode(DcMotor.RunMode.STOP_AND_RESET_ENCODER);
        dreapta_f.setMode(DcMotor.RunMode.STOP_AND_RESET_ENCODER);
        dreapta_s.setMode(DcMotor.RunMode.STOP_AND_RESET_ENCODER);

        stanga_f.setMode(DcMotor.RunMode.RUN_USING_ENCODER);
        stanga_s.setMode(DcMotor.RunMode.RUN_USING_ENCODER);
        dreapta_f.setMode(DcMotor.RunMode.RUN_USING_ENCODER);
        dreapta_s.setMode(DcMotor.RunMode.RUN_USING_ENCODER);

        stanga_f.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
        stanga_s.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
        dreapta_f.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
        dreapta_s.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);

        stanga_f.setDirection(DcMotor.Direction.FORWARD);
        stanga_s.setDirection(DcMotor.Direction.FORWARD);
        dreapta_f.setDirection(DcMotor.Direction.REVERSE);
        dreapta_s.setDirection(DcMotor.Direction.REVERSE);

        motor_cremaliera.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
        motor_brat.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);

        telemetry.addData("Path0",  "Starting at %7d :%7d",
                          stanga_f.getCurrentPosition(),
                          stanga_s.getCurrentPosition());
        telemetry.update();

        // Wait for the game to start (driver presses PLAY)
        waitForStart();

        //in zona asta codati
        brat(0.3,-30,10);
        
        //

        telemetry.addData("Path", "Complete");
        telemetry.update();
    }`


