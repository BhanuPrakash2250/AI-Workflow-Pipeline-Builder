# Pipeline Builder - Full Stack Application

A modern web application for building and validating data processing pipelines. Drag-and-drop nodes to create workflows, connect them with edges, and submit for validation and analysis.

## 📋 Overview

This project consists of:
- **Frontend**: React-based visual pipeline builder with drag-and-drop interface
- **Backend**: FastAPI server that validates and analyzes pipelines

Perfect for learning full-stack development, React Flow integration, and REST API design.

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8+ (Backend)
- Node.js 14+ and npm (Frontend)

### 1. Setup Backend

```bash
cd fullstack_project/backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run server
uvicorn main:app --reload --port 8000
```

Server runs on **http://localhost:8000**

### 2. Setup Frontend

```bash
cd fullstack_project/frontend

# Install dependencies
npm install

# Start development server
npm start
```

App opens on **http://localhost:3001** (or next available port)

---

## 📖 Project Structure

```
fullstack_project/
├── backend/
│   ├── main.py              # FastAPI application
│   ├── requirements.txt      # Python dependencies
│   └── README.md           # Backend documentation
│
├── frontend/
│   ├── src/
│   │   ├── App.js           # Main React component
│   │   ├── store.js         # Zustand state management
│   │   ├── ui.js            # React Flow canvas
│   │   ├── toolbar.js       # Node palette
│   │   ├── submit.js        # Submit button & API calls
│   │   ├── draggableNode.js # Draggable node component
│   │   ├── nodes/           # Custom node definitions
│   │   │   ├── inputNode.js
│   │   │   ├── llmNode.js
│   │   │   ├── outputNode.js
│   │   │   └── textNode.js
│   │   ├── index.js         # React entry point
│   │   └── index.css        # Styles
│   ├── package.json
│   ├── public/
│   └── README.md           # Frontend documentation
│
└── README.md               # This file
```

---

## 🎯 Features

### Frontend
- **Drag & Drop Interface**: Drag nodes from toolbar to canvas
- **Node Types**: Input, LLM, Output, Text
- **Visual Connections**: Connect nodes with animated edges
- **Real-time State Management**: Zustand for centralized state
- **React Flow Integration**: Professional node-based UI
- **Responsive Canvas**: Zoom, pan, fit-to-view controls

### Backend
- **Pipeline Validation**: Accepts nodes and edges as JSON
- **DAG Detection**: Validates that pipeline is acyclic
- **Graph Analysis**: Counts nodes and edges
- **RESTful API**: Clean endpoint design
- **CORS Enabled**: Works seamlessly with frontend
- **Error Handling**: Comprehensive error responses

---

##  API Endpoints

### GET `/`
Health check endpoint

**Response:**
```json
{
  "Ping": "Pong"
}
```

### POST `/pipelines/parse`
Submit a pipeline for validation and analysis

**Request Body:**
```json
{
  "nodes": [
    {
      "id": "customInput-1",
      "type": "customInput",
      "position": {"x": 100, "y": 100},
      "data": {"id": "customInput-1", "nodeType": "customInput"}
    }
  ],
  "edges": [
    {
      "source": "customInput-1",
      "target": "llm-1",
      "sourceHandle": "customInput-1-value",
      "targetHandle": "llm-1-system"
    }
  ]
}
```

**Response:**
```json
{
  "num_nodes": 3,
  "num_edges": 2,
  "is_dag": true,
  "status": "success"
}
```

---

## How to Use

### Building a Pipeline

1. **Add Nodes**
   - Drag "Input" button to canvas → creates input node
   - Drag "LLM" button to canvas → creates LLM processing node
   - Drag "Output" button to canvas → creates output node
   - Drag "Text" button to canvas → creates text processing node

2. **Connect Nodes**
   - Click and drag from a node's output handle (right side)
   - Drag to another node's input handle (left side)
   - Creates an animated edge showing the connection

3. **Configure Nodes**
   - Click on input/output nodes to edit parameters
   - Set names and types for each node

4. **Submit Pipeline**
   - Click "Submit Pipeline" button
   - Frontend sends all nodes and edges to backend
   - Backend validates and returns analysis
   - See results in confirmation dialog

### Pipeline Example

A valid pipeline might look like:
```
Input Node → LLM Node → Output Node
```

This creates:
- 3 nodes
- 2 edges (Input→LLM, LLM→Output)
- Valid DAG structure ✅

---

## 🛠️ Technology Stack

### Frontend
- **React** - UI library
- **React Flow** - Node-based UI framework
- **Zustand** - State management
- **CSS** - Styling

### Backend
- **FastAPI** - Modern Python web framework
- **Pydantic** - Data validation
- **Python 3.8+** - Backend runtime

---

## 🔍 Key Implementation Details

### Backend DAG Validation
Uses **Kahn's Algorithm** (topological sort) to detect cycles:
- Counts in-degrees for all nodes
- Processes nodes with in-degree 0
- If all nodes processed → Valid DAG ✅
- If some nodes remain → Contains cycle ❌

### Frontend State Management
Zustand store manages:
- `nodes[]` - All nodes on canvas
- `edges[]` - All connections
- `nodeIDs` - ID counter for unique names
- `onConnect()` - Handle new connections
- `onNodesChange()` - Handle node movements
- `addNode()` - Add node to state

### React Flow Setup
- Custom node types (Input, LLM, Output, Text)
- Smooth step connection lines
- Animated edges with arrows
- Snap-to-grid (20px)
- Mini-map for navigation

---

## 🧪 Testing the Application

### Test Case 1: Basic Pipeline
1. Drag Input → LLM → Output (3 nodes, 2 edges)
2. Click Submit
3. Expected: `{num_nodes: 3, num_edges: 2, is_dag: true}`

### Test Case 2: Multiple Inputs
1. Drag Input × 2, LLM × 1, Output × 1 (4 nodes)
2. Connect both inputs to LLM, LLM to Output (3 edges)
3. Click Submit
4. Expected: `{num_nodes: 4, num_edges: 3, is_dag: true}`

### Test Case 3: Disconnected Nodes
1. Drag 3 nodes, NO connections (3 nodes, 0 edges)
2. Click Submit
3. Expected: `{num_nodes: 3, num_edges: 0, is_dag: true}`

---

## ⚠️ Troubleshooting

### Backend won't start
```bash
# Check if port 8000 is in use
lsof -i :8000  # macOS/Linux
netstat -ano | findstr :8000  # Windows

# Use different port
uvicorn main:app --reload --port 8001
```

### Frontend won't start
```bash
# Clear npm cache
npm cache clean --force

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install

# Try different port
npm start
# Say 'Y' when asked if you want to use a different port
```

### CORS errors
- Backend should have CORS enabled ✅
- Frontend calls `http://localhost:8000` - ensure backend is running
- Check browser console for detailed error messages

### Drag & drop not working
- Ensure buttons are draggable (should have `draggable=true`)
- Check that React Flow container is visible
- Try refreshing the page

---

## 📚 Further Development

### Potential Features
- Save/load pipelines from database
- Node parameters and configuration UI
- Pipeline execution simulation
- Export pipeline as code
- Undo/redo functionality
- Node library management
- Real data flow visualization

### Code Improvements
- Add TypeScript for type safety
- Add unit tests (Jest, pytest)
- Implement proper error boundaries
- Add logging system
- Database integration
- Authentication/authorization

---

## 📄 License

MIT License - feel free to use this for learning and projects!

---

## 👨‍💻 Support

For issues or questions:
1. Check the individual README files in `frontend/` and `backend/`
2. Review the troubleshooting section above
3. Check browser console for frontend errors
4. Check terminal output for backend errors

---

**Happy building! 🚀**
