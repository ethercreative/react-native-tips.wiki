Whenever you use an `Animated.event`, set the second argument to **`{ useNativeDriver: true }`**. This will tell react to use native animations, instead of JS ones. This will make your animations smoooooooth.

```js
Animated.event(
	[{nativeEvent: {contentOffset: {y: this.state.scrollY}}}],
	{ useNativeDriver: true }
);
```

One caveat is that certain style properties can't be animated natively (i.e. `width`, `height`). See [this whitelist](https://github.com/facebook/react-native/blob/master/Libraries/Animated/src/NativeAnimatedHelper.js#L102) for what you can animate.

See [Linking Animations to Scroll Position in React Native](https://medium.com/xebia/linking-animations-to-scroll-position-in-react-native-5c55995f5a6e#.qzrfx8ebm) for more.