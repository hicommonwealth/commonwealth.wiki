```
import React, { useState, useEffect } from 'react';

const MyComponent = () => {
  const [inputValue, setInputValue] = useState('');

  useEffect(() => {
    let timerId;
    const handleInputChange = (e) => {
      clearTimeout(timerId);
      timerId = setTimeout(() => {
        setInputValue(e.target.value);
      }, 500);
    };

    return () => {
      clearTimeout(timerId);
    };
  }, []);

  return (
    <input onChange={handleInputChange} value={inputValue} />
  );
};

export default MyComponent;
```