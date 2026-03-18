Te propongo una estructura **feature-first + capa de datos separada**, porque para aprender React Native con Expo te deja crecer sin enredarte rápido.

No pude inspeccionar el código real de esos repos desde aquí porque no tengo acceso directo al contenido de GitHub en esta sesión. Si luego me pegas el árbol del proyecto o los archivos clave (`package.json`, `App.tsx`, estructura de `src`, controladores de Spring), te la ajusto exactamente a tus repos. Aun así, para tu objetivo de aprendizaje, esta es una muy buena base.

## Qué haría

Usaría esta idea:

* **Spring Boot** = fuente de verdad de negocio, auth, inventario, movimientos, reportes.
* **Expo / React Native** = cliente móvil enfocado en flujos operativos.
* **Arquitectura móvil** = simple al inicio, pero lista para escalar:

  * `presentation`
  * `application`
  * `domain`
  * `infrastructure`

Eso en React Native se traduce muy bien así:

```txt
src/
  app/
    navigation/
    providers/
    store/
  modules/
    auth/
      screens/
      components/
      hooks/
      services/
      types/
    products/
      screens/
      components/
      hooks/
      services/
      types/
    inventory/
      screens/
      components/
      hooks/
      services/
      types/
    movements/
      screens/
      components/
      hooks/
      services/
      types/
    warehouses/
      screens/
      components/
      hooks/
      services/
      types/
  shared/
    components/
    hooks/
    utils/
    constants/
    theme/
    types/
  core/
    api/
    storage/
    config/
    errors/
```

## Por qué esta estructura

Porque separa bien 4 cosas:

### 1. `modules/`

Cada módulo representa una parte del negocio:

* auth
* productos
* almacenes
* inventario
* movimientos de entrada/salida
* usuarios
* reportes

Eso hace que no mezcles pantallas con servicios globales sin orden.

### 2. `core/api/`

Aquí va todo lo común para consumir Spring Boot:

* cliente HTTP
* interceptores
* refresh token
* manejo de errores
* configuración de `baseURL`

Ejemplo:

```txt
core/
  api/
    client.ts
    endpoints.ts
    interceptors.ts
```

### 3. `shared/`

Todo lo reutilizable:

* botones
* inputs
* loaders
* modales
* utilidades
* validaciones
* tema

### 4. `app/`

Lo más global:

* navegación
* providers
* estado global
* bootstrap de la app

---

# Estructura de consumo de la API

Yo evitaría llamar la API directamente desde las pantallas.

La pantalla debe hablar con un **hook** o con un **service** del módulo, no con `axios/fetch` directamente.

## Flujo recomendado

```txt
Screen
  -> Hook
    -> Service del módulo
      -> core/api/client
        -> Spring Boot API
```

Ejemplo:

```txt
InventoryScreen
  -> useInventory()
    -> inventoryService.getStock()
      -> apiClient.get('/inventory')
```

## Ejemplo real

### `core/api/client.ts`

```ts
import axios from 'axios';

export const apiClient = axios.create({
  baseURL: 'http://TU_IP_LOCAL:8080/api',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});
```

### `modules/inventory/services/inventory.service.ts`

```ts
import { apiClient } from '@/core/api/client';
import { StockItem } from '../types/stock.types';

export const inventoryService = {
  async getStock(): Promise<StockItem[]> {
    const response = await apiClient.get('/inventory');
    return response.data;
  },

  async getProductStock(productId: number): Promise<StockItem> {
    const response = await apiClient.get(`/inventory/${productId}`);
    return response.data;
  },
};
```

### `modules/inventory/hooks/useInventory.ts`

```ts
import { useEffect, useState } from 'react';
import { inventoryService } from '../services/inventory.service';
import { StockItem } from '../types/stock.types';

export function useInventory() {
  const [data, setData] = useState<StockItem[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const loadStock = async () => {
    try {
      setLoading(true);
      setError(null);
      const result = await inventoryService.getStock();
      setData(result);
    } catch (e) {
      setError('No se pudo cargar el inventario');
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    loadStock();
  }, []);

  return {
    data,
    loading,
    error,
    reload: loadStock,
  };
}
```

### `modules/inventory/screens/InventoryScreen.tsx`

```tsx
import React from 'react';
import { View, Text, FlatList } from 'react-native';
import { useInventory } from '../hooks/useInventory';

export default function InventoryScreen() {
  const { data, loading, error } = useInventory();

  if (loading) return <Text>Cargando...</Text>;
  if (error) return <Text>{error}</Text>;

  return (
    <View>
      <FlatList
        data={data}
        keyExtractor={(item) => String(item.id)}
        renderItem={({ item }) => (
          <Text>{item.productName} - {item.quantity}</Text>
        )}
      />
    </View>
  );
}
```

---

# Qué librerías usaría

Para que aprendas bien, iría con estas:

* **Expo Router** o **React Navigation**
* **Axios** para HTTP
* **TanStack Query** para consumo de API
* **Zustand** para estado global simple
* **React Hook Form + Zod** para formularios
* **NativeWind** o **StyleSheet** para estilos
* **Expo SecureStore** para token
* **JWT decode** si usas JWT

## Mi combinación favorita para tu caso

* **TanStack Query**: datos del backend
* **Zustand**: auth, usuario actual, settings
* **SecureStore**: token persistente

Queda muy limpio:

* servidor/data remota → Query
* estado global pequeño → Zustand
* persistencia segura → SecureStore

---

# Estructura concreta que te recomiendo

```txt
src/
  app/
    navigation/
      RootNavigator.tsx
      AuthNavigator.tsx
      MainTabsNavigator.tsx
    providers/
      QueryProvider.tsx
      ThemeProvider.tsx
    store/
      auth.store.ts

  core/
    api/
      client.ts
      interceptors.ts
      endpoints.ts
    config/
      env.ts
    storage/
      secure-storage.ts
    errors/
      api-error.ts

  modules/
    auth/
      screens/
        LoginScreen.tsx
      components/
        LoginForm.tsx
      hooks/
        useLogin.ts
      services/
        auth.service.ts
      types/
        auth.types.ts

    products/
      screens/
        ProductListScreen.tsx
        ProductDetailScreen.tsx
      services/
        products.service.ts
      hooks/
        useProducts.ts
      types/
        product.types.ts

    inventory/
      screens/
        InventoryScreen.tsx
      services/
        inventory.service.ts
      hooks/
        useInventory.ts
      types/
        inventory.types.ts

    movements/
      screens/
        RegisterEntryScreen.tsx
        RegisterExitScreen.tsx
        MovementHistoryScreen.tsx
      services/
        movements.service.ts
      hooks/
        useMovements.ts
      types/
        movement.types.ts

    warehouses/
      screens/
        WarehouseListScreen.tsx
      services/
        warehouses.service.ts
      hooks/
        useWarehouses.ts
      types/
        warehouse.types.ts

  shared/
    components/
      AppButton.tsx
      AppInput.tsx
      Loader.tsx
      EmptyState.tsx
      ErrorState.tsx
      ScreenContainer.tsx
    constants/
      colors.ts
      routes.ts
    utils/
      formatDate.ts
      formatQuantity.ts
    theme/
      index.ts
```

---

# Cómo mapearlo contra Spring Boot

Tu backend seguramente tendrá entidades como:

* `User`
* `Product`
* `Category`
* `Warehouse`
* `Inventory`
* `Movement`
* `Supplier`

En móvil no copies las entidades tal cual. Mejor crea **DTOs del cliente**.

Ejemplo:

```ts
export type ProductDto = {
  id: number;
  name: string;
  sku: string;
  stock: number;
  warehouseName: string;
};
```

Y si el backend responde raro o muy anidado, haces un mapper:

```ts
export function mapProductResponse(data: any): ProductDto {
  return {
    id: data.id,
    name: data.name,
    sku: data.code,
    stock: data.inventory?.quantity ?? 0,
    warehouseName: data.warehouse?.name ?? '',
  };
}
```

Eso te desacopla del backend.

---

# Flujos que sí haría primero

Para aprender bien, yo priorizaría este roadmap:

## Fase 1

* Login
* Listado de productos
* Ver stock actual
* Listado de movimientos

## Fase 2

* Registrar entrada de inventario
* Registrar salida
* Buscar producto
* Filtros por almacén/categoría

## Fase 3

* Escaneo de código de barras con Expo
* Modo offline simple
* Dashboard pequeño
* Notificaciones

---

# Auth: cómo consumir Spring Boot

Si tu backend usa JWT, estructura así:

## `auth.service.ts`

```ts
import { apiClient } from '@/core/api/client';

type LoginRequest = {
  email: string;
  password: string;
};

type LoginResponse = {
  token: string;
  refreshToken?: string;
  user: {
    id: number;
    name: string;
    email: string;
    role: string;
  };
};

export const authService = {
  async login(payload: LoginRequest): Promise<LoginResponse> {
    const response = await apiClient.post('/auth/login', payload);
    return response.data;
  },
};
```

## `auth.store.ts`

```ts
import { create } from 'zustand';

type User = {
  id: number;
  name: string;
  email: string;
  role: string;
};

type AuthState = {
  token: string | null;
  user: User | null;
  setSession: (token: string, user: User) => void;
  logout: () => void;
};

export const useAuthStore = create<AuthState>((set) => ({
  token: null,
  user: null,
  setSession: (token, user) => set({ token, user }),
  logout: () => set({ token: null, user: null }),
}));
```

## interceptor

```ts
import { apiClient } from './client';
import { useAuthStore } from '@/app/store/auth.store';

apiClient.interceptors.request.use((config) => {
  const token = useAuthStore.getState().token;

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

---

# Lo que evitaría

Para este proyecto de aprendizaje, evitaría:

* Redux Toolkit si todavía estás consolidando bases
* arquitectura hexagonal demasiado estricta
* demasiadas carpetas `usecases`, `repositories`, `entities`, `adapters` desde el día 1
* meter toda la lógica en `screens`
* hacer llamadas `fetch` duplicadas por todos lados

Primero aprende bien:

* navegación
* separación por módulos
* estado remoto
* auth
* formularios
* errores
* tipado

---

# Cómo dejarlo escalable sin complicarte

Mi punto medio ideal sería:

## nivel simple

* `screens`
* `components`
* `services`
* `hooks`
* `types`

## nivel intermedio

Agregar:

* `mappers`
* `validators`
* `store`
* `query keys`

Ejemplo:

```txt
products/
  screens/
  components/
  hooks/
  services/
  types/
  mappers/
  validators/
```

---

# Qué endpoints esperaría del backend

Para que la app móvil quede bien, buscaría exponer algo parecido a esto:

```txt
POST   /auth/login
GET    /products
GET    /products/{id}
GET    /warehouses
GET    /inventory
GET    /inventory/product/{id}
GET    /movements
POST   /movements/entry
POST   /movements/exit
GET    /users/me
```

Si el backend no tiene endpoints pensados para móvil, mejor crear DTOs/endpoints más simples para la app que reutilizar respuestas muy pesadas del panel web.

---

# Mi recomendación final

Yo arrancaría con esta convención:

```txt
src/
  app/
  core/
  modules/
  shared/
```

Y dentro de cada módulo:

```txt
screens/
components/
services/
hooks/
types/
```

Eso te da:

* orden
* escalabilidad
* buena práctica
* curva de aprendizaje razonable

## Resumen práctico

Tu app Expo debería consumir Spring Boot así:

* **`core/api`** para configuración HTTP global
* **`modules/*/services`** para llamadas a endpoints
* **`modules/*/hooks`** para lógica de UI y carga de datos
* **`screens`** solo para pintar y manejar interacción
* **`store`** solo para sesión/auth y cosas globales
* **TanStack Query + Zustand** como combinación principal

## Si yo estuviera armándolo hoy

haría primero estos módulos:

* `auth`
* `products`
* `inventory`
* `movements`
* `warehouses`

y después añadiría:

* barcode scanner
* offline cache
* dashboard

Si quieres, te puedo dejar el siguiente paso ya armado: una **estructura de carpetas exacta para `logitrack-movile-warehouse-management`** con archivos base (`apiClient`, `authStore`, `productsService`, `InventoryScreen`, `RootNavigator`) lista para empezar.
