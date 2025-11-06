## Assignment
For this weeks assignment, I ended up making a virtual plant. The idea was to use the concepts learned in class like onclick, calling the functions and DOM to make a plant grow each time the water button is pressed. 
These are the DOMS used in the project: 
* Water button
* Reset button
* Plant stem element
* Water count display
* Message display
* Container for the plant

There are two listeners used in it. both of them are onclick, one is to reset the plant and the other is to water it. I tried adding a timer function using the time set out, but it didnt work out very well so I deleted it.

For the functions, this playground has three. The first one is to make the stem grow upon watering it, the second one is to reset it and the third one adds a flower when the stem is at height 10 or more.

## Readings 
### Chapter 18
* The decrease counter function helps achieve the decrement timer method. It takes a text, changes it into a numebr and then using the if condition statemnet decreases it until the counter is zero. But i am confused. In the book here is converts counter element into a number and assigns it to counter.
 const counter = Number(counterElement.textContent);

But here const counterElement = document.getElementById("counter");, it is taking the counter and putting it inside the counter element. Wouldn't that make it go into an infinite loop? unless both counter are two different things?

* the setTimeout() function allows an event to occur after a few secounds

* An animation can be added to an object like a block by taking its x/y cordinated and incrementing teh respective cordinate with a defined value. Condition loop can be used to start or stop the animation.

### Chapter 20
Websever: it publishes websites and runs software programs
webclient: the machine asking for a server is known as webclient.
HTTP protocol: Allows to machines to be able to communicate with each other.

### Chapter 21
Fetch(): Standard way to send a asynchonous HTTP request

When fetch method is executed, it returns a promise which is one of these states: pending, rejected, fulfilled. 


