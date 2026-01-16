## Description

`generateMock` generates a fully mocked object for a given TypeScript type by analyzing your project’s source code using the TypeScript compiler API (`ts-morph`). It automatically fills all properties with default mock values and allows you to provide overrides to customize specific fields.

This utility helps simplify unit testing by avoiding the need to manually construct large or complex test objects, while still enabling control over test values.

---

## Usage

Assume a UserProfile Type is declared
```ts
type UserProfile = {
  id: number;
  name: string;
  address: {
    city: string;
    zip: string;
  };
  preferences: {
    theme: string;
    notifications: boolean;
  };
  createdAt: Date;
};
```

A mock object of type `UserProfile` can be quickly created with `createMock`
```ts
import { generateMock } from 'ts-mock';

// Generate a full mock object for the UserProfile type
const mockUser: UserProfile = generateMock("UserProfile");

// Generate a mock with some overrides
const mockWithOverrides: UserProfile = generateMock('UserProfile', {
  name: 'Jean-Luc',
  preferences: { notifications: true },
});

console.log(mockWithOverrides.name);        // Output: Jean-Luc
console.log(mockWithOverrides.address.zip); // Output: (auto-generated default)
```

`generateMock` can be used with **vitest** like so
```ts
import { generateMock } from 'ts-mock';

it('should update the user theme', () => {
  const mockUser: UserProfile = generateMock("UserProfile", {
    preferences: { theme: "light" },
  });
  
  const updatedMockUser: UserProfile = updateTheme(mockUser, 'dark');
  
  expect(updatedMockUser.preferences.theme).toBe('dark');
});
```