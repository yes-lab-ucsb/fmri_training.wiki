# What is TMux?

TMux, short for Terminal Multiplexer, is a command-line tool that allows you to create multiple virtual terminals within a single terminal session. It's particularly useful for remote connections to servers because it enables you to maintain persistent terminal sessions, detach and reattach them, and run processes in the background.

Here's a simple explanation of TMux and its benefits for remote server connections:

1. Multiple terminal sessions: With TMux, you can create multiple terminal sessions or windows within a single SSH connection. Each session can contain one or more windows, and each window can have multiple panes, essentially dividing your terminal screen into multiple areas. This allows you to work with several shells or applications simultaneously without needing to open multiple SSH connections.

2. Session persistence: TMux allows you to detach from a session while keeping it running in the background. This means that you can disconnect from your SSH session or close your terminal window without losing any running processes or the current state of your work. You can later reattach to the session, even from a different machine or SSH connection, and continue where you left off.

3. Window management: TMux provides various commands and shortcuts to manage windows and panes within a session. You can create new windows, switch between them, split panes horizontally or vertically, resize panes, and rearrange them according to your needs. This flexibility helps you organize your work and switch between different tasks efficiently.

4. Sharing sessions: TMux allows multiple users to collaborate on the same terminal session. It enables you to share your session with other users, granting them read-only or read-write access. This feature is valuable for pair programming or providing remote assistance.

TMux simplifies remote server connections by providing a versatile and persistent terminal environment. It helps you multitask, maintain continuity in your work, and collaborate effectively with others, making it an essential tool for remote administration and development tasks.

# How to use it?

For your first session, simply start by typing "tmux" with a fresh session:

This will create a new tmux session with a nice all-green status bar at the bottom.

For further functions, you can check https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/.