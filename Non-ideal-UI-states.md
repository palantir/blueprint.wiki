It is often helpful to think of UI architecture as a stack of various states:

![image](https://cloud.githubusercontent.com/assets/723999/20288724/64e1f326-aaa3-11e6-84bb-2d53efe82f76.png)

> Image from http://scotthurff.com/posts/why-your-user-interface-is-awkward-youre-ignoring-the-ui-stack

- __Blank state__: when a container has just been created and there's no data that belongs in it, or when its content has been intentionally removed.
- __Loading state__: when a container is about to be populated with data, a good practice is to show a spinner with optional text below.
- __Error state__: when something went wrong (for instance, 404 and 500 HTTP errors). In this case, a good practice is to add a call to action directing the user what to do next.