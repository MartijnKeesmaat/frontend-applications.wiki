This document is used to write out my thoughts about the frameworks I've used in the past. Why are they useful? Is there one that is the best? I will focus mostly on Svelte since it is the framework of choice for this project.

Since I started working with frameworks one variable kept coming up.

## The opinions of framework
As the name says, frameworks offer a frame for you to work in. Each framework uses a different frame. For me an important variable here is how opinionated it is. Angular for example is very opinionated. It is the first framework I worked with. Angular for me at the time was a major constraint because of its opinions and steep learning curve. My javascript skills were lacking and I was mostly familiar with jQuery. I quickly stopped using Angular and went back to the basics. 

Vue was the second framework I worked with after I learned the basics. I was able to use its features which at times seemed like magic. As fun as it was to work, I still felt constrained by the frame. Sometimes I just wanted to wrap my code in a conditional, for example. Which I couldn't do because of the Vue template. I could also be that my knowledge of Vue was lacking

React was a breath of fresh air. I love how much of React is just Javascript. It's also less opinionated than the previous frameworks mentioned.

## Svelte
Then there is Svelte. I was totally blown away when I first started writing some components and adding data to those. Within a couple of minutes, I had a grasp of how to work with it. Svelte makes React feel like Angular. Meaning it makes React seem complex. Svelte has a lot of similar features that are much easier to write for developers. It should also be faster since the code doesn't compile in the browser. 

As great as Svelte has been so far, it does come with some drawbacks...

After implementing the routes in my app I ran into a couple of problems. This concurred with two of the main flaws of Svelte. The first being the immaturity of Svelte which makes resolving bugs more difficult. There just isn't too much support on forums. The second problem of Svelte is also a strength.

Svelte is the most unopinionated framework out there at the moment. This makes debugging more difficult. With Angular 2, for example, you use Typescript and Angular itself is very opinionated. So if you do something that doesn't work, you will know why that is.

This code shows the power of Svelte. Just a variable which is then used in the template
```
<script>
  let name = 'world';
</script>

<h1>Hello {name}!</h1>
```

This compiles to 53 lines of code which make this work. It compiles to something similar to what you would write in React. In React, for example, you would create a class, extend it, put a constructor and super in that. Then you would export that class. Which doesn't do anything yet, it's just boilerplate. This is the first example from the [Svelte site](https://svelte.dev/). If you click on JS output you see code below. 

```
let name = 'world';

class App extends SvelteComponent {
  constructor(options) {
    super();
       init(this, options, null, create_fragment, safe_not_equal, []);
  }
}

export default App;
```

## Best starter framework
Because most people are working for the first time with a framework, I was thinking what the best framework would be for most. I think we discard Angular right away because of its complexity. The learning curve of the Angular framework extends past these two weeks for people who have no experience with others.

Then there is Svelte. Svelte is by far the easiest framework to work with. It's great for smaller projects like these. There is one problem, however. The community is too small for finding good support. If something breaks, you will probably have to find out yourself.

Vue is a good option since it's fairly simple to start with. What I like about Vue is that there is some magic. Using things like the `v-bind` and displaying that on the page amazed the first seeing it. There is also a downside to this. The downside is that there can be too much magic. This can make the javascript feel go away.

React to me is the best starter framework. It has the best balance of framework and javascript. It isn't as opinionated as other frameworks yet provides good value. The main reason for choosing to use React for your first framework is that you mostly write vanilla Javascript. Even if you were to switch to others, you still have a solid basis of Javascript knowledge.
