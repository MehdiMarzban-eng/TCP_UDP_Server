# TCP and UDP text transformations

A Java client sends a sentence and a sequence of operations over one TCP connection. A coordinator called `Master` sends each operation to a separate UDP worker on the same machine. The reply from one worker becomes the input to the next.

For example, entering `36` turns `Hello World` into `HELLO WORLD` and then `HELLOWORLD`. The client receives both intermediate results.

## Run the example

Use a JDK with `javac` and `java` on your path. The example was checked with JDK 8. Run it on an isolated development machine because the servers bind to all available interfaces.

From the repository root, compile the classes.

```sh
cd Ping
javac Client.java Master.java Echo.java Reverse.java Upper.java Lower.java Caesar.java Yours.java
```

Open four terminals in the `Ping` directory. Run one command per terminal, in order, leaving each server running.

| Terminal | Command | Role |
| --- | --- | --- |
| 1 | `java Upper` | Uppercase worker |
| 2 | `java Yours` | Space removal worker |
| 3 | `java Master` | TCP coordinator on port 8888 |
| 4 | `java Client localhost 8888` | Interactive client |

In the client, enter `Hello World` at the sentence prompt, then `36` at the operation prompt. Enter the digits together without spaces.

```text
Upper Output: HELLO WORLD
noSpace Output: HELLOWORLD
```

Enter `!!!` at the next sentence prompt to exit the client. Stop any remaining server processes with Ctrl+C.

## Choose other operations

Start the worker for each digit you plan to use before sending the request. The coordinator waits for a UDP reply without a timeout, so a missing worker can leave the client waiting indefinitely.

| Digit | Operation | Worker command | UDP port |
| --- | --- | --- | ---: |
| 1 | Echo the input | `java Echo` | 8889 |
| 2 | Reverse the text | `java Reverse` | 8890 |
| 3 | Convert to uppercase | `java Upper` | 8891 |
| 4 | Convert to lowercase | `java Lower` | 8892 |
| 5 | Apply a two-position character shift | `java Caesar` | 8893 |
| 6 | Remove spaces | `java Yours` | 8894 |

## Implementation notes

- [Client.java](Ping/Client.java) expects two arguments but connects to a fixed `localhost:8888` address.
- [Master.java](Ping/Master.java) processes the digits from left to right, forwarding each result to the client over TCP. It does not launch the workers.
- Use short ASCII sentences. The coordinator has a 100-byte UDP receive buffer and the code mixes byte lengths with character counts.
