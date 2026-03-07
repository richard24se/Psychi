# React Native Fundamentals 📱

> Desarrollo móvil multiplataforma con React Native.

---

## Componentes

```tsx
import React, { useState } from 'react';
import { View, Text, TextInput, TouchableOpacity, FlatList, StyleSheet } from 'react-native';

function TodoApp() {
  const [todos, setTodos] = useState<string[]>([]);
  const [input, setInput] = useState('');

  return (
    <View style={styles.container}>
      <TextInput
        style={styles.input}
        value={input}
        onChangeText={setInput}
        placeholder="Add todo"
      />
      <TouchableOpacity style={styles.button} onPress={() => {
        setTodos([...todos, input]);
        setInput('');
      }}>
        <Text style={styles.buttonText}>Add</Text>
      </TouchableOpacity>
      <FlatList
        data={todos}
        renderItem={({ item }) => <Text style={styles.item}>{item}</Text>}
        keyExtractor={(_, i) => i.toString()}
      />
    </View>
  );
}
```

---

## React Native vs Flutter

| Feature | React Native | Flutter |
|---------|-------------|---------|
| Language | TypeScript/JS | Dart |
| UI | Native components | Custom widgets |
| Performance | Good | Better |
| Hot Reload | ✅ | ✅ |
| Community | Large | Growing |

---

## Conceptos Relacionados

- [[React Hooks Deep Dive]] - React Hooks
- [[TypeScript Best Practices]] - TypeScript
- [[Progressive Web Apps]] - PWA

---

*"Learn once, write everywhere."*
