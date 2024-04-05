### Night before
1. Charge Airbrakes LiPo
2. Charge RunCam
3. Ensure there is space on RunCam sd card

### Setup
```bash
cd ~/Airbrakes
```

### Verify Airbrakes can deploy
run
```bash
python3.12 -m Scripts.test_airbrakes
```
Test 0 and 1 to ensure deployment

### Mock flight with file data
(TODO)

----
## Launch Pad

### Start Camera
1. Power on the RunCam
2. Connect to phone to the WiFi (password is 1234567890)
3. Ensure that viewing angle is good
4. Start recording

### Start Airbrakes
**START TMUX AS STATED ON LAUNCH CHECKLIST**

If tmux is not active, the payload will stop running as soon as we loose connection
the `> /dev/null` may or may not be needed. If it is, all output to stdout will
be thrown away (but logs will still be saved to log files)
```bash
python3.12 main.py > /dev/null
```