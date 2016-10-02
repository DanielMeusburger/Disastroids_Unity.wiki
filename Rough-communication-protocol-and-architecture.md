1. Game server is started and is waiting for "new Controller" message via NetworkInputManager
2. NetworkInputManager receives a "new Controller" message
3. NIM creates an ID for the controller (IP ?) and store the controller in a list
    1. The "new Controller" message can trigger the apparition of a new player if a script is listening to NIM
4. Now, NIM listen also for "movement" messages from the above mentionned ID


JSON messages accepted : 

    {
        "type":"CODE",
        "x":0.0,
        "y":0.0,
        "z":0.0
    }

CODE can be "Move", "Rotate" or "Fire".