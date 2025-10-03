# 自定义Hooks

To-Do List Pro 使用自定义 Hooks 封装可复用的逻辑，提高代码的可维护性和复用性。

## Hooks 设计原则

### 1. 单一职责
每个 Hook 只负责一个特定的功能。

### 2. 可复用性
Hook 应该可以在多个组件中复用。

### 3. 命名规范
Hook 名称以 `use` 开头，采用 camelCase 命名。

### 4. 类型安全
使用 TypeScript 定义 Hook 的参数和返回值类型。

## 核心 Hooks

### 1. useTodoStore Hook
基于 Zustand 的状态管理 Hook。

**功能**：
- 提供对应用状态的访问
- 封装状态操作方法
- 支持状态订阅

**使用示例**：
```javascript
import useTodoStore from '../store/todoStore';

const MyComponent = () => {
  const tasks = useTodoStore(state => state.tasks);
  const addTask = useTodoStore(state => state.addTask);
  
  // 使用状态和操作方法
};
```

### 2. useEnhancedStorage Hook
增强的存储 Hook，提供数据持久化和同步功能。

**功能**：
- 数据持久化到 IndexedDB
- 数据同步操作
- 加密存储支持

**API**：
```javascript
const { loadFromPersistentStorage, performSynchronization } = useEnhancedStorage();
```

**使用示例**：
```javascript
import useEnhancedStorage from '../hooks/useEnhancedStorage';

const MyComponent = () => {
  const { loadFromPersistentStorage, performSynchronization } = useEnhancedStorage();
  
  useEffect(() => {
    loadFromPersistentStorage();
  }, [loadFromPersistentStorage]);
  
  const handleSync = async () => {
    await performSynchronization();
  };
};
```

### 3. useTaskPerformance Hook
任务性能优化 Hook，提供任务相关的性能优化功能。

**功能**：
- 任务统计计算
- 虚拟分页支持
- 任务过滤优化
- 批量操作优化

**API**：
```javascript
const {
  taskStatistics,
  useVirtualPagination,
  useTaskFilter,
  useBatchOperations
} = useTaskPerformance();
```

**使用示例**：
```javascript
import useTaskPerformance from '../hooks/useTaskPerformance';

const MyComponent = () => {
  const {
    taskStatistics,
    useVirtualPagination,
    useTaskFilter,
    useBatchOperations
  } = useTaskPerformance();
  
  // 使用统计信息
  const stats = taskStatistics;
  
  // 使用虚拟分页
  const { items, currentPage, totalPages, goToPage } = useVirtualPagination(tasks);
  
  // 使用任务过滤
  const { filteredTasks, filters, updateFilters } = useTaskFilter();
  
  // 使用批量操作
  const {
    selectedTaskIds,
    toggleTaskSelection,
    toggleSelectAll,
    batchUpdate,
    batchDelete
  } = useBatchOperations();
};
```

## 功能性 Hooks

### 1. useVirtualPagination Hook
虚拟分页 Hook，优化大量数据的展示性能。

**功能**：
- 数据分页处理
- 分页状态管理
- 页面跳转功能

**参数**：
- `items`: 要分页的数据数组
- `itemsPerPage`: 每页显示的项目数（默认20）

**返回值**：
- `items`: 当前页的项目
- `currentPage`: 当前页码
- `totalPages`: 总页数
- `goToPage`: 跳转到指定页的方法
- `hasNext`: 是否有下一页
- `hasPrev`: 是否有上一页

**使用示例**：
```javascript
const MyComponent = ({ tasks }) => {
  const {
    items: paginatedTasks,
    currentPage,
    totalPages,
    goToPage,
    hasNext,
    hasPrev
  } = useVirtualPagination(tasks, 10);
  
  return (
    <div>
      <TaskList tasks={paginatedTasks} />
      <Pagination
        current={currentPage}
        total={totalPages}
        onChange={goToPage}
      />
    </div>
  );
};
```

### 2. useTaskFilter Hook
任务过滤 Hook，提供高效的任务过滤功能。

**功能**：
- 多条件任务过滤
- 过滤状态管理
- 过滤条件更新

**参数**：
- `initialFilters`: 初始过滤条件

**返回值**：
- `filteredTasks`: 过滤后的任务列表
- `filters`: 当前过滤条件
- `updateFilters`: 更新过滤条件的方法

**使用示例**：
```javascript
const MyComponent = () => {
  const {
    filteredTasks,
    filters,
    updateFilters
  } = useTaskFilter({
    text: '',
    tag: 'all',
    priority: 'all',
    status: 'all'
  });
  
  const handleSearch = (searchText) => {
    updateFilters({ text: searchText });
  };
  
  return (
    <div>
      <SearchInput onSearch={handleSearch} />
      <TaskList tasks={filteredTasks} />
    </div>
  );
};
```

### 3. useBatchOperations Hook
批量操作 Hook，提供任务批量操作功能。

**功能**：
- 任务选择管理
- 批量更新操作
- 批量删除操作

**返回值**：
- `selectedTaskIds`: 已选择的任务ID数组
- `toggleTaskSelection`: 切换任务选择状态
- `toggleSelectAll`: 全选/取消全选
- `batchUpdate`: 批量更新任务
- `batchDelete`: 批量删除任务

**使用示例**：
```javascript
const MyComponent = () => {
  const {
    selectedTaskIds,
    toggleTaskSelection,
    toggleSelectAll,
    batchUpdate,
    batchDelete
  } = useBatchOperations();
  
  const handleSelectAll = (checked) => {
    toggleSelectAll(checked, tasks.map(t => t.id));
  };
  
  const handleBatchDelete = () => {
    batchDelete();
  };
  
  const handleBatchComplete = () => {
    batchUpdate({ completed: true });
  };
};
```

## 工具类 Hooks

### 1. useLocalStorage Hook
LocalStorage 操作 Hook，简化 LocalStorage 的使用。

**功能**：
- 数据存储到 LocalStorage
- 从 LocalStorage 读取数据
- 数据更新和删除

**使用示例**：
```javascript
const useLocalStorage = (key, initialValue) => {
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      return initialValue;
    }
  });
  
  const setValue = (value) => {
    try {
      setStoredValue(value);
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error('设置 LocalStorage 失败:', error);
    }
  };
  
  return [storedValue, setValue];
};
```

### 2. useDebounce Hook
防抖 Hook，优化频繁触发的操作。

**功能**：
- 延迟执行函数
- 防止频繁触发
- 支持取消操作

**使用示例**：
```javascript
const useDebounce = (value, delay) => {
  const [debouncedValue, setDebouncedValue] = useState(value);
  
  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);
    
    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);
  
  return debouncedValue;
};
```

### 3. useAsync Hook
异步操作 Hook，简化异步操作的处理。

**功能**：
- 异步操作状态管理
- 加载状态跟踪
- 错误处理

**使用示例**：
```javascript
const useAsync = (asyncFunction, immediate = true) => {
  const [status, setStatus] = useState('idle');
  const [value, setValue] = useState(null);
  const [error, setError] = useState(null);
  
  const execute = useCallback(() => {
    setStatus('pending');
    setValue(null);
    setError(null);
    
    return asyncFunction()
      .then(response => {
        setValue(response);
        setStatus('success');
      })
      .catch(error => {
        setError(error);
        setStatus('error');
      });
  }, [asyncFunction]);
  
  useEffect(() => {
    if (immediate) {
      execute();
    }
  }, [execute, immediate]);
  
  return { execute, status, value, error };
};
```

## 自定义业务 Hooks

### 1. useTaskReminders Hook
任务提醒 Hook，处理任务提醒逻辑。

**功能**：
- 提醒时间检查
- 浏览器通知发送
- 提醒状态管理

### 2. useDataEncryption Hook
数据加密 Hook，处理数据加密和解密。

**功能**：
- 数据加密
- 数据解密
- 加密状态管理

### 3. useCloudSync Hook
云同步 Hook，处理数据同步逻辑。

**功能**：
- 数据上传
- 数据下载
- 同步状态跟踪

## Hooks 测试

### 1. 单元测试
为每个 Hook 编写单元测试，确保功能正确性。

### 2. 集成测试
测试 Hook 与其他组件的集成。

### 3. 性能测试
测试 Hook 的性能表现。

## Hooks 最佳实践

### 1. 参数验证
对 Hook 的参数进行验证，确保参数的有效性。

### 2. 错误处理
在 Hook 中正确处理错误，提供友好的错误信息。

### 3. 性能优化
使用 useMemo、useCallback 等优化 Hook 性能。

### 4. 类型安全
使用 TypeScript 为 Hook 提供类型定义。

### 5. 文档说明
为 Hook 提供清晰的文档说明。

## Hooks 扩展

### 1. 插件系统
支持通过插件扩展 Hook 功能。

### 2. 中间件支持
支持中间件扩展 Hook 功能。

### 3. 自定义配置
支持自定义配置 Hook 行为。

## Hooks 规范

### 1. 命名规范
- Hook 名称以 `use` 开头
- 使用 camelCase 命名
- 名称应能清晰表达 Hook 的功能

### 2. 返回值规范
- 返回值应保持一致性
- 使用对象形式返回多个值
- 提供清晰的返回值说明

### 3. 副作用处理
- 正确处理副作用
- 在适当的时候清理副作用
- 提供副作用的取消机制

### 4. 测试规范
- 每个 Hook 都应有对应的测试
- 测试应覆盖主要功能
- 测试代码应清晰易懂