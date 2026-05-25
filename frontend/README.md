# Pipeline Builder Frontend

A modern React application for building visual data processing pipelines. Drag and drop nodes, connect them with edges, and submit to backend for validation and analysis.

## 🚀 Quick Start

### Prerequisites
- Node.js 14 or higher
- npm (comes with Node.js)

### Installation

1. **Navigate to frontend directory**
```bash
cd fullstack_project/frontend
```

2. **Install dependencies**
```bash
npm install
```

3. **Start development server**
```bash
npm start
```

✅ App opens automatically on **http://localhost:3001**

If port 3001 is in use, you'll be asked if you want to use another port. Press `Y` and it will use the next available port.

---

## 📋 Dependencies

### Key Libraries
- **react** (18.x) - UI library
- **react-flow-renderer** - Node-based diagram library
- **zustand** - State management
- **axios** - HTTP requests (optional, using fetch)

See `package.json` for complete dependency list.

---

## 🎨 Project Structure

```
frontend/
├── src/
│   ├── index.js              # React entry point
│   ├── index.css             # Global styles
│   ├── App.js                # Main component
│   ├── store.js              # Zustand state management
│   ├── ui.js                 # React Flow canvas
│   ├── toolbar.js            # Node palette
│   ├── submit.js             # Submit button & API
│   ├── draggableNode.js      # Draggable button component
│   └── nodes/                # Custom node components
│       ├── inputNode.js      # Input node
│       ├── llmNode.js        # LLM/processing node
│       ├── outputNode.js     # Output node
│       └── textNode.js       # Text processing node
├── public/
│   ├── index.html            # HTML entry point
│   ├── manifest.json         # PWA manifest
│   └── robots.txt
├── package.json
└── README.md                 # This file
```

---

## 🎯 Core Features

### 1. Drag & Drop Interface
Users drag buttons from toolbar onto canvas to create nodes.

**File:** `draggableNode.js`

```javascript
const onDragStart = (event, nodeType) => {
  event.dataTransfer.setData('application/reactflow', 
    JSON.stringify({ nodeType }));
  event.dataTransfer.effectAllowed = 'move';
};
```

### 2. Node Types

#### Input Node (`inputNode.js`)
- User configures input name and type
- Has output handle on right side
- Properties: Name, Type (Text/File)

#### LLM Node (`llmNode.js`)
- Processing/AI node
- 2 input handles on left (system, prompt)
- 1 output handle on right (response)
- Represents AI/ML processing

#### Output Node (`outputNode.js`)
- Receives processed data
- User configures output name and type
- Input handle on left
- Properties: Name, Type (Text/Image)

#### Text Node (`textNode.js`)
- Generic text processing node
- Input and output handles

### 3. React Flow Canvas (`ui.js`)
Professional node-based diagram interface.

**Features:**
- Zoom in/out controls
- Pan across canvas
- Fit-to-view
- Mini-map for navigation
- Snap-to-grid (20px)
- Smooth step connections
- Animated edges

### 4. State Management (`store.js`)
Zustand store manages:
- `nodes[]` - Array of all nodes
- `edges[]` - Array of all connections
- `nodeIDs` - Counter for unique node IDs

### 5. API Integration (`submit.js`)
Sends pipeline data to backend and displays results.

---

## 🎮 How to Use

### Step 1: Add Nodes
Click and drag buttons from toolbar onto canvas

### Step 2: Position Nodes
Click and drag nodes to reposition

### Step 3: Connect Nodes
Drag from output handle to input handle

### Step 4: Configure Nodes
Click nodes to edit properties

### Step 5: Submit Pipeline
Click "Submit Pipeline" to validate

---

## 🛠️ Development

### Run Development Server
```bash
npm start
```

### Build for Production
```bash
npm run build
```

### Run Tests
```bash
npm test
```

---

## 🐛 Troubleshooting

### Frontend Won't Start
```bash
rm -rf node_modules package-lock.json
npm install
npm start
```

### Can't Drag Nodes
- Ensure buttons are visible in toolbar
- Try refreshing page
- Check browser console for errors

### Submit Button Not Working
- Verify backend is running on localhost:8000
- Test backend: `curl http://localhost:8000/`
- Check Network tab in DevTools

---

## 📚 Learning Resources

- [React Documentation](https://react.dev/)
- [React Flow Docs](https://reactflow.dev/)
- [Zustand Guide](https://github.com/pmndrs/zustand)

---

## 🔒 Security Notes

For production:
- Use HTTPS
- Add authentication
- Validate all inputs
- Use environment variables for API URLs

---

**Frontend is production-ready! Deploy with confidence. 🚀**
