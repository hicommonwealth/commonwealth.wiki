Component Story Format (CSF) is the recommended way to [write stories](https://storybook.js.org/docs/react/writing-stories/introduction). It's an [open standard](https://github.com/ComponentDriven/csf) based on ES6 modules that is portable beyond Storybook.

## Default export

The default export defines metadata about your component, including the component itself, its title and more.

The most used properties are _component_ and _title_. The _component_ field is required and used by addons for automatic prop table generation and display of other component metadata. The _title_ field is optional and should be unique (i.e., not re-used across files).

## Example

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

export const Spinner: Story = ({...args}) => <CWSpinner {...args} />;
```

On the story above the component is shown inside the "Molecules" folder as follows:

![image](https://github.com/hicommonwealth/commonwealth/assets/30223098/c69ab6a9-23de-42da-8585-afa042e8c7cb)


Next page: [Defining stories](https://github.com/hicommonwealth/commonwealth/wiki/Defining-stories)

## References

* [Component Story Format](https://storybook.js.org/docs/react/api/csf)