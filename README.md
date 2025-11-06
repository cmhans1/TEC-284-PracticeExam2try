# TEC-284-PracticeExam2try
Turn on LEDs with push button
import time
import random
from gpiozero import LED, Button

# Define GPIO pins
redLed = LED(27)
greenLed = LED(17)
blueLed = LED(22)
# Adjust pin numbers if needed
redPushButton = Button(25)  # Adjust pin number if needed
greenPushButton = Button(24)
bluePushButton = Button(23)

def main():
    try:
        while True: # Always run the underlying code...
            print("Press the button to turn on the LED.")
    
    pushButton.wait_for_press()  # Wait for button press
    time.sleep(0.030)  # Debounce delay
    
def displayLED(LED):

    # This is an example of how to turn on LEDs for a specific number
    if LED == redPushButton:
        redLed.on()
    
    if LED == greenPushButton:
        greenLed.on()
        
    if LED == bluePushButton:
        blueLed.on()
        
    time.sleep(1)
    
    ledsOff()

def ledsOff():
    #Turn off all LEDs.
    redLed.off()
    greenLed.off()
    blueLed.off()
    
if __name__ == "__main__":
    main()
