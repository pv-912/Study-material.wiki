**React Only Updates What’s Necessary**
React DOM compares the element and its children to the previous one, and only applies the DOM updates necessary to bring the DOM to the desired state.

`// Correct
this.setState(function(state, props) {
  return {
    counter: state.counter + props.increment
  };
});`