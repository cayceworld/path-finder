# Path Finder

A route planner I started in 2022 while learning JavaScript, and never finished. You draw routes on a 10×10 grid, pick a start and a finish, and the app should show the shortest way between them. It's written in plain JavaScript without a framework.

I'm coming back to it to finish the main part, the path search, and to fix my old bugs. I use it for hands-on JavaScript practice: no AI, I write all the code myself.

## To finish

- [ ] Find the shortest route between start and finish
- [ ] Show the route on the grid
- [ ] Show a message when there is no route

## Known bugs

**Drawing**
- [ ] You can finish drawing with an empty grid
- [ ] Removing a field from the middle splits the route into two parts

**Start and finish**
- [ ] You can click "Compute" without picking a start and a finish
- [ ] If you unselect the start and then click the finish, one field becomes both
- [ ] The start and finish disappear on the result page

**Start again**
- [ ] The old route stays on the grid
- [ ] You can't pick a new start and finish the second time

**Pages**
- [ ] Refreshing the About page opens the Finder page

## Clean up

- [ ] Remove `console.log` calls and commented-out code

## Run it

```bash
npm install
npm run watch
```

The site opens at http://localhost:3000.
