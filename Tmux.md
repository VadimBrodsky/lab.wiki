## Tmux

### Sessions

Create a new named session
```shell
tmux new-session -s session_name
tmux new -s session_name
tmux new -s background_session -d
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


### Windows
New session with named window
```shell
tmux new -s session_session -n window_name

# command mode
new-window -n window_name
new-window -n processes "htop"  # initial command for the window
```


### Prefix commands
```
# Windows
<P> d - detach from session
<P> c - create new window
<P> , - rename window
<P> n - next window
<P> p - previous window
<P> 1 - jump to window 1 (0..9)
<P> f - find window by name
<P> w - select window from list
<P> & - kill window with confirmation

# Panes
<P> % - split window vertically
<P> " - split window horizontally
<P> o - cycle through the panes
<P> up / down / left / right - to move around the panes
<P> space - cycle through pane layouts
<p> x - kill pane with confirmation

<P> : - enter command mode
<P> ? - list of predefined tmux keybindings
```
