# Live Diagnostics Info
The NTVS live diagnostics allow you to collect information about how NTVS is performing and any errors it has encountered. This is useful when reporting issues and when investigating problems.

To enable live diagnostics, open `Tools -> Node.js Tools -> Diagnostic Info`, and check `Enable Node.js Tools Live Diagnostics output pane`.

![image](https://cloud.githubusercontent.com/assets/762848/9069314/685274da-3a9d-11e5-9c9b-4f539c7a6690.png)

Then, during your debug sessions, output will be available in the **Node.js Tools Live Diagnostics** output pane

![image](https://cloud.githubusercontent.com/assets/762848/9069425/01571078-3a9e-11e5-9224-1d8b95016ecf.png)

When you run into an issue, you can just copy and paste the last debug session output into a window (each debug session begins with a bunch of `------`s.
