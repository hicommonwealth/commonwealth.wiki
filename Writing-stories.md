## Basics

When writing stories to a component we essentially need to
* Import components we want to show
* Define the Component Story Format
* Write one or more stories

Below is a simple [story for the Spinner component](https://github.com/hicommonwealth/commonwealth/blob/master/packages/commonwealth/.storybook/stories/molecules/Spinner.stories.tsx) that has all 3:

```typescript
import React from 'react';
import type { Meta, StoryObj } from "@storybook/react";

import { CWSpinner } from '../../../client/scripts/views/components/component_kit/cw_spinner';

const spinner = {
  title: 'Molecules/Spinner',
  component: CWSpinner,
} satisfies Meta<typeof CWSpinner>;

export default spinner;
type Story = StoryObj<typeof spinner>;

export const Spinner: Story = { render: () => <CWSpinner /> }
```

## Args and argTypes

Additionally we can set the default [args](https://github.com/hicommonwealth/commonwealth/wiki/Args) for a story control and [more information](https://github.com/hicommonwealth/commonwealth/wiki/ArgTypes) about them:

```typescript
import React from 'react';
import type { Meta, StoryObj } from "@storybook/react";

import { CWSpinner } from '../../../client/scripts/views/components/component_kit/cw_spinner';

const spinner = {
  title: 'Molecules/Spinner',
  component: CWSpinner,
} satisfies Meta<typeof CWSpinner>;

export default spinner;
type Story = StoryObj<typeof spinner>;

export const Spinner: Story = {
  args: {
    size: "xl",
  },
  argTypes: {
    size: {
      control: { type: "radio" },
      options: ["xxs", "xs", "small", "medium", "large", "xl", "xxl"],
    },
  },
  render: ({...args}) => <CWSpinner {...args} />
};

```

## Two or more stories for the same component

Some components have variations that can be displayed in different stories.

The [stories for the Button component](https://github.com/hicommonwealth/commonwealth/blob/master/packages/commonwealth/.storybook/stories/atoms/Button.stories.tsx) were separated by button type (e.g. primary, secondary, tertiary, etc.)

## Controls

[Storybook control](https://github.com/hicommonwealth/commonwealth/wiki/Controls) allows us to interact with the components and change their appearance. [This example](https://github.com/hicommonwealth/commonwealth/wiki/Storybook-Introduction#page-example) shows the interaction with controls for the Tag component.

## Custom component function

dfasdfasdf

---

Next page: [Using common components](https://github.com/hicommonwealth/commonwealth/wiki/Using-common-components)