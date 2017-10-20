1. One Input mqtt channel is used by all devices. Also, one output channel is the same for all communication.
1. All commands result in status response.

Status message

    {
        name: living_motion_1,
        type: motion_sensor,
        status: on,
        state: ok
    }

Command message

    {
        name: living_motion_1,
        status: on
    }

name in command can be `all`, all devices will respond.