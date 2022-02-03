[Home](Home) **▸ Keyboard**

To start creating keyboard event handlers, you need to initialize their operation:
```typescript
Player.key.init();
```

Creating a key click event handler:
```typescript
Player.key(Keys.YES, (player) => player.spawn());
```
Where <code>Keys.YES</code> is the bitmask of the keys.<br />
And the handler is taken as the second argument.