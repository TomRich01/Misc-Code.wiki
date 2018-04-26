`[SerializeField]` - allows coders to make it easier for the designer.

`Awake, Start, Update` - most common Unity functions, I believe there are more but haven't used them yet.

` private void DebugKeys()
    {
        if (Input.GetKeyDown(KeyCode.L))
        {
            LoadNextLevel();
        }
        else if (Input.GetKeyDown(KeyCode.C))
        {
            collisionsDisabled = !collisionsDisabled;
        }

    }` - great use of an if-else statement.

`void OnCollisionEnter(Collision collision)
    {
        if (state != State.Alive || !collisionsDisabled) { return; } // ignore collisions when dead

        switch (collision.gameObject.tag)
        {
            case "Friendly":
                // do nothing
                break;
            case "Finished":
                StartSuccessSequence();
                break;
            default:
                StartDeathSequence();
                break;
        }
    }` - great use of a switch statment.
