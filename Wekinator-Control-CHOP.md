**TouchDesigner ↔︎ Wekinator OSC Bridge**

---

### Summary

The **Wekinator OSC Bridge CHOP** is a fully scriptable, fault-tolerant TouchDesigner Script CHOP that enables robust real-time communication with [[Wekinator](http://www.wekinator.org/)](http://www.wekinator.org/). It provides a complete OSC interface for training, running, and managing machine learning models directly from TouchDesigner, making it ideal for HCI prototyping, live performances, and interactive installations.

This CHOP includes low-level OSC socket communication, advanced control over DTW gestures, model selection, name assignment, and input-output management — all without requiring external Python dependencies.

---

### Contents

* Summary
* Parameters – General Page
* Parameters – OSC Page
* Parameters – Input Sending
* Parameters – Control
* Parameters – DTW Control
* Parameters – Example Management
* Parameters – Advanced
* Parameters – Common Page
* Operator Inputs
* Output Channels
* Common CHOP Info Channels
* Common Operator Info Channels

---

### Parameters – General Page

**Sample Rate** `samplerate`
: CHOP output sample rate (Hz).

**Number of Inputs** `numinputs`
: Number of input values to send to Wekinator.

---

### Parameters – OSC Page

**TD Listening Port** `tdlistenport`
: UDP port to receive OSC messages from Wekinator.

**Wekinator Host** `wekinatorhost`
: IP address or hostname of the machine running Wekinator.

**Wekinator Port** `wekinatorlistenport`
: UDP port to send OSC messages to Wekinator.

**Input OSC Address** `inputmessage`
: OSC address used to send input values to Wekinator.

**Main Output OSC Address** `outputmessage`
: Expected OSC address for main prediction output.

---

### Parameters – Input Sending

**Mode** `sendingmode`
: Choose `Automatic` (sends every frame) or `Manual` (sends only when pulsed).

**Send Input Now** `sendnow`
: Immediately sends current input values to Wekinator.

---

### Parameters – Control

**Record Examples** `record`
: Toggle example recording on Wekinator.

**Train Model** `train`
: Starts model training when enabled.

**Run Models** `run`
: Starts model inference when enabled.

**Cancel Training** `canceltrain`
: Sends cancel command to interrupt current training.

---

### Parameters – DTW Control

**Gesture ID** `gestureid`
: DTW gesture identifier to record/delete.

**Start DTW Recording** `startdtwrecording`
: Begin recording new DTW example.

**Stop DTW Recording** `stopdtwrecording`
: End current DTW recording.

---

### Parameters – Example Management

**Delete All Examples** `deleteallexamples`
: Clears all recorded examples in Wekinator.

**Target Output** `targetoutput`
: Select which output class to affect.

**Delete Examples for Output** `deleteoutputexamples`
: Clears examples for a specific output class.

**Output Values (CSV)** `setoutputvalues`
: Comma-separated values to override current output vector.

**Send Output Values** `sendoutputvalues`
: Sends output vector to Wekinator.

---

### Parameters – Advanced

**Names (CSV)** `namelist`
: Set input or output names via comma-separated list.

**Set Input Names** `setinputnames`
: Sends names to Wekinator.

**Set Output Names** `setoutputnames`
: Sends output names to Wekinator.

**Model Indices (CSV)** `modellist`
: Define which models to activate/deactivate.

**Enable Model Recording** `enablemodelrecording`
**Disable Model Recording** `disablemodelrecording`
**Enable Model Running** `enablemodelrunning`
**Disable Model Running** `disablemodelrunning`

---

### Parameters – Common Page

Standard TouchDesigner CHOP Common parameters apply (Time Slice is OFF).

---

### Operator Inputs

**Input 0** — Optional: CHOP with input values to send to Wekinator.

---

### Output Channels

* `output1`, `output2`, ...: Main prediction values received from `/wek/outputs`
* `output_[address]_X`: Additional outputs for other OSC addresses
* `dtw_event_ID`: Event triggers when DTW gesture ID is matched

---

### Common CHOP Info Channels

* `start`: Sample start index
* `length`: Number of samples in CHOP
* `sample_rate`: Output rate in Hz
* `num_channels`: Output channels
* `time_slice`: Always 0

---

### Common Operator Info Channels

* `total_cooks`, `cook_time`, `cook_frame`, `cook_abs_frame`, etc.
* Useful for monitoring performance

---

**TouchDesigner Build**: Compatible with builds supporting threading and socket

**Category**: CHOPs

**PythonIcon.png** `wekinatorOSCCHOP_Class`