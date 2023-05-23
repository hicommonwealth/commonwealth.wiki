Example for the [Text component](https://github.com/hicommonwealth/commonwealth/blob/master/packages/commonwealth/.storybook/stories/atoms/Text.stories.tsx):

```typescript
export const Text: Story = {
  // ...
  args: {
    children: "Display1 semi bold",
    fontWeight: "semiBold",
    fontStyle: undefined,
    type: "d1",
    disabled: false,
    isCentered: false,
    noWrap: false,
  },
  argTypes: {
    disabled: {
      options: [ true, false ],
    },
    fontStyle: {
      control: { type: "inline-radio" },
      options: [ undefined, 'italic', 'uppercase' ],
    },
    fontWeight: {
      control: { type: "inline-radio" },
      options: [ "regular", "medium", "semiBold", "bold", "black", "italic", "uppercase" ],
    },
    isCentered: {
      options: [ true, false ],
    },
    noWrap: {
      options: [ true, false ],
    },
    type: {
      control: { type: "inline-radio" },
      options: [ "d1", "d2", "h1", "h2", "h3", "h4", "h5", "b1", "b2", "caption", "buttonSm", "buttonLg", "buttonMini" ],
    },
  },
  // ...
};
```

https://github.com/hicommonwealth/commonwealth/assets/30223098/b8afc832-7cb3-442a-8e90-1054b07c0332





---

Next page: [Parameters](https://github.com/hicommonwealth/commonwealth/wiki/Parameters)