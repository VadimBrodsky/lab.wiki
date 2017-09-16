## Tmux

### Sessions

Create a new named session
```shell
tmux new-session -s session_name
tmux new -s session_name
tmux new -s background_session -d
```

Detach from a session
```
<prefix> d
```

Listing sessions
```shell
tmux list-sessions
tmux ls
```

Attaching to a session
```shell
tmux attach
tmux a
tmux attach -t session_name
```

Killing sessions
```shell
tmux kill-session -t session_name
```