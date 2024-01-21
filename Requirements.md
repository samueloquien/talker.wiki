# High level requirements

* Talker shall capture the user's voice and provide an audio response.
* Talker shall use AI to process the user input and generate responses.

# Design inputs

* Talker must provide a TALK button that, while held, will capture the voice of the user.
* While the TALK button, is pressed, its caption must change to LISTENING...
* After the TALK button is released, its caption must change to ANSWERING and be disabled until the answer from Talker has been played complete.
* If no valid text can be interpreted from the recorded audio, Talker must answer explaining it.
* If the duration of the recorded audio is less than 500ms, it must not be processed/answered at all.
* Talker should use Google services for speech recognition and synthesis.
* Talker should allow the user to interrupt it while answering.
* Talker should implement asynchronous text synthesis, so that it can begin speaking out a response even if the full answer hasn't been provided by the AI yet.
* Talker should define a set of commands for configuring it: reset instructions, set speech speed, set voice gender, etc.
* Talker should provide a way of setting the working language via UI.
* Talker could allow to read in text the whole conversation in its UI.
* Talker could implement smart listening: the app listens, waiting for a keyword that triggers a conversation. During a conversation, there is no need to click anything or use any keyword. The app understands when to answer. After the conversation is inactive for a while, it needs the keyword again.