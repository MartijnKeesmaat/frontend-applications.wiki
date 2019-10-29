This page documents the main features that are live in the final version. Which can be viewed [here](https://frontend-applications.mpkeesmaat.now.sh/). After the concept and design phase I kept updating the experience. I stripped and added elements mostly in the video view. The result page changed in the interactions. 

Below you see the main features that were implemented in the final version.

## Camera scope
This is just a visual effect mentioned on the [design page](https://github.com/MartijnKeesmaat/frontend-applications/wiki/Design). 

![27a72acc257f89714964efb8dfe28f1f](https://user-images.githubusercontent.com/8048514/67623558-04d52000-f827-11e9-87e5-ff73643136e1.gif)


### How it's created
These are the steps used to create this effect.
1. create a canvas and add it to the DOM
2. add a radial gradient to the canvas
3. add a background color to the canvas
4. subtract the radial gradient from the background
5. position the gradient on mousemove

The subtracting work very similar to how it works in Photoshop. With photoshop you have access to blend-modes. Color, overlay, lighten, etc. The canvas API has access to similar features. If you use canvas it's called [globalCompositeOperation](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/globalCompositeOperation). 

Here is a snippet used for adding the background and using the composite operation used for subtracting other layers.
```
ctx.fillStyle = backgroundColor;
ctx.fillRect(0, 0, w, h);
ctx.globalCompositeOperation = "destination-out";
```

![output_bc4fXM](https://user-images.githubusercontent.com/8048514/67765414-60342780-fa4c-11e9-98b2-58d440409e06.gif)

Then we move it via a `mousemove event listener`. 

Every time the user moves its mouse, we paint a new frame on the canvas. Through the event, we pass to the function which is then used as the position for the radial gradient.

```
function drawOnMouseMove(e) {
  const mouseX = parseInt(e.clientX - offsetX);
  const mouseY = parseInt(e.clientY - offsetY);
  drawSpotlight(mouseX, mouseY, spotSize);
}
```

## Snapshots
![89e2c58bcb7e7fcdbbf9d1d66f7ae356](https://user-images.githubusercontent.com/8048514/67623677-72358080-f828-11e9-8df8-6c20e2676cf0.gif)

### Video series
De snapshots worden in de localStorage bewaard en meegenomen bij de volgende video's.
![0f3106ff191293a1b8b9cd104ed128ed](https://user-images.githubusercontent.com/8048514/67623655-27b40400-f828-11e9-8fbc-2a4ab1c3127d.gif)

### Result
![1506bec30d90e37b527198c3c9873ccc](https://user-images.githubusercontent.com/8048514/67623822-0522ea80-f82a-11e9-8bd7-0c414fe60e51.gif)