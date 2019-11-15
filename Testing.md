#### Testing
#### [Jest](https://jestjs.io/) and [Enzyme](https://airbnb.io/enzyme/)
A JavaScript testing framework focused on simplicity. Our unit tests will be powered by Jest and snapshot testing, but we will need the tools Enzyme brings to test React code specifically.

Underneath it all Jest is Jasmine. It has a very familiar syntax.

```js
import { selectVisibleTodos } from './todosSelectors';

describe('todosSelectors', () => {
  describe('selectVisibleTodos', () => {
    test('should return only the uncompleted todos', () => {
      const state = {
        todos: {
          todos: [
            { title: 'flerm' },
            { title: 'yeet', done: true },
          ],
        },
        filters: {
          showCompleted: false,
          labels: '',
        },
      };
      const expectedTodos = [
        { title: 'flerm' },
      ];

      expect(selectVisibleTodos(state)).toEqual(expectedTodos);
    });
  });
});
```
Enzyme provides helpers for testing React components. In this example we are also making use of a Jest feature called snapshot testing.

```js
import React from 'react';
import { shallow } from 'enzyme';
import toJson from 'enzyme-to-json';
import configureStore from 'redux-mock-store';

import TodoList from './TodoList';

const mockStore = configureStore();
const initialState = { todos: { todos: [] }, filters: '' };
const store = mockStore(initialState);

describe('<TodosList />', () => {
  describe('render()', () => {
    test('renders the compnent', () => {
      const wrapper = shallow(<TodoList store={store} />);

      expect(toJson(wrapper)).toMatchSnapshot();
    });
  });
});
```
Snapshot testing allows us to keep a [snapshot](https://github.com/igreulich/todos/blob/master/src/features/todos/__snapshots__/TodoList.spec.js.snap), or a string representation of the DOM that a component renders, and compare a new render to what we expect.

With snapshot testing, if a test fails, that means there is a difference between the render and the snapshot. If you made a change, and this is expected, you simply update your snapshots. If you made a change, and this ISN'T expected, you know you found a bug.
