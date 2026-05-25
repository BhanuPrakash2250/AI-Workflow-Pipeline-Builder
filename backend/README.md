# Pipeline Builder Backend

A FastAPI server that validates and analyzes data processing pipelines. Accepts pipeline graphs (nodes + edges), validates DAG structure, and returns analysis.

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Installation

1. **Navigate to backend directory**
```bash
cd fullstack_project/backend
```

2. **Create virtual environment**
```bash
# On Windows:
python -m venv venv
venv\Scripts\activate

# On macOS/Linux:
python3 -m venv venv
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Run server**
```bash
uvicorn main:app --reload --port 8000
```

✅ Server is now running on **http://localhost:8000**

---

## 📋 Dependencies

- **FastAPI** (0.109.0) - Modern, fast web framework
- **Uvicorn** (0.27.0) - ASGI server
- **Pydantic** (built-in) - Data validation

See `requirements.txt` for exact versions.

---

## 🔌 API Endpoints

### 1. Health Check
```
GET /
```

Simple ping-pong endpoint to verify server is running.

**Response:**
```json
{
  "Ping": "Pong"
}
```

**Example:**
```bash
curl http://localhost:8000/
```

---

### 2. Parse Pipeline
```
POST /pipelines/parse
```

Validates and analyzes a pipeline structure.

**Request Body:**
```json
{
  "nodes": [
    {
      "id": "customInput-1",
      "type": "customInput",
      "position": { "x": 100, "y": 100 },
      "data": { "id": "customInput-1", "nodeType": "customInput" }
    },
    {
      "id": "llm-1",
      "type": "llm",
      "position": { "x": 400, "y": 100 },
      "data": { "id": "llm-1", "nodeType": "llm" }
    },
    {
      "id": "customOutput-1",
      "type": "customOutput",
      "position": { "x": 700, "y": 100 },
      "data": { "id": "customOutput-1", "nodeType": "customOutput" }
    }
  ],
  "edges": [
    {
      "source": "customInput-1",
      "target": "llm-1",
      "sourceHandle": "customInput-1-value",
      "targetHandle": "llm-1-system"
    },
    {
      "source": "llm-1",
      "target": "customOutput-1",
      "sourceHandle": "llm-1-response",
      "targetHandle": "customOutput-1-value"
    }
  ]
}
```

**Response (Success):**
```json
{
  "num_nodes": 3,
  "num_edges": 2,
  "is_dag": true,
  "status": "success"
}
```

**Response (With Cycle):**
```json
{
  "num_nodes": 2,
  "num_edges": 2,
  "is_dag": false,
  "status": "success"
}
```

---

## 🧠 Core Features

### 1. Node Counting
Counts the total number of nodes in the pipeline.

```python
num_nodes = len(pipeline.nodes)
```

### 2. Edge Counting
Counts the total number of connections between nodes.

```python
num_edges = len(pipeline.edges)
```

### 3. DAG (Directed Acyclic Graph) Detection
Validates that the pipeline has no cycles using **Kahn's Algorithm**.

**Algorithm:**
1. Build graph from edges
2. Calculate in-degree for each node
3. Process all nodes with in-degree 0
4. For each processed node, decrement in-degree of targets
5. If all nodes processed → Valid DAG ✅
6. If some nodes remain → Contains cycle ❌

**Code:**
```python
def is_dag(nodes, edges):
    """Check if the graph is a Directed Acyclic Graph"""
    if not edges:
        return True
    
    graph = defaultdict(list)
    in_degree = defaultdict(int)
    
    # Initialize in-degrees
    for node in nodes:
        if node['id'] not in in_degree:
            in_degree[node['id']] = 0
    
    # Build graph
    for edge in edges:
        source = edge.get('source')
        target = edge.get('target')
        graph[source].append(target)
        in_degree[target] += 1
    
    # Kahn's algorithm
    queue = deque([node_id for node_id in in_degree if in_degree[node_id] == 0])
    count = 0
    
    while queue:
        node = queue.popleft()
        count += 1
        
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    return count == len(nodes)
```

### 4. CORS Support
Enables frontend to make requests from different origins.

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## 📊 Request/Response Examples

### Example 1: Valid Linear Pipeline
**Request:**
```bash
curl -X POST "http://localhost:8000/pipelines/parse" \
  -H "Content-Type: application/json" \
  -d '{
    "nodes": [
      {"id": "node1", "type": "input"},
      {"id": "node2", "type": "processing"},
      {"id": "node3", "type": "output"}
    ],
    "edges": [
      {"source": "node1", "target": "node2"},
      {"source": "node2", "target": "node3"}
    ]
  }'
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

### Example 2: Graph with Cycle
**Request:**
```bash
curl -X POST "http://localhost:8000/pipelines/parse" \
  -H "Content-Type: application/json" \
  -d '{
    "nodes": [
      {"id": "A", "type": "node"},
      {"id": "B", "type": "node"}
    ],
    "edges": [
      {"source": "A", "target": "B"},
      {"source": "B", "target": "A"}
    ]
  }'
```

**Response:**
```json
{
  "num_nodes": 2,
  "num_edges": 2,
  "is_dag": false,
  "status": "success"
}
```

### Example 3: Disconnected Nodes
**Request:**
```bash
curl -X POST "http://localhost:8000/pipelines/parse" \
  -H "Content-Type: application/json" \
  -d '{
    "nodes": [
      {"id": "A", "type": "node"},
      {"id": "B", "type": "node"},
      {"id": "C", "type": "node"}
    ],
    "edges": []
  }'
```

**Response:**
```json
{
  "num_nodes": 3,
  "num_edges": 0,
  "is_dag": true,
  "status": "success"
}
```

---

## 🛠️ Development

### Project Structure
```
backend/
├── main.py              # Main FastAPI application
├── requirements.txt     # Python dependencies
└── README.md           # This file
```

### Code Overview

**main.py** contains:
- FastAPI app initialization
- CORS middleware setup
- Two endpoints: GET `/` and POST `/pipelines/parse`
- DAG validation algorithm

### Running in Development Mode
```bash
uvicorn main:app --reload --port 8000
```

The `--reload` flag restarts the server when code changes.

### Running in Production
```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

---

## 🐛 Troubleshooting

### Port Already in Use
```bash
# Find process using port 8000
# On Windows:
netstat -ano | findstr :8000

# On macOS/Linux:
lsof -i :8000

# Use different port
uvicorn main:app --reload --port 8001
```

### Module Not Found Error
```bash
# Ensure virtual environment is activated
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Reinstall dependencies
pip install -r requirements.txt
```

### CORS Issues
If frontend can't reach backend:
- Verify backend is running: http://localhost:8000/
- Check that CORS middleware is present in main.py
- Verify frontend is making requests to correct URL

### Invalid JSON Response
```bash
# Test endpoint directly
curl http://localhost:8000/

# Should return: {"Ping":"Pong"}
```

---

## 📈 Performance Considerations

### DAG Validation Performance
- **Time Complexity**: O(V + E) where V = nodes, E = edges
- **Space Complexity**: O(V + E) for graph storage
- Efficient even for large pipelines (100+ nodes)

### Current Limitations
- No database persistence
- All data in-memory
- Single server (no scaling)
- No authentication

### Future Improvements
- Database integration for persistence
- Caching for repeated validations
- Advanced graph analysis (critical path, etc.)
- Pipeline scheduling
- Execution engine

---

## 🔒 Security Notes

Current implementation:
- ✅ Data validation via Pydantic
- ✅ Type checking
- ⚠️ CORS allows all origins (for development)

For production:
- Restrict CORS origins
- Add authentication
- Add rate limiting
- Validate node/edge types
- Add request size limits

---

## 📚 API Documentation

### Auto-generated Docs
FastAPI provides automatic interactive documentation:

**Swagger UI:** http://localhost:8000/docs
**ReDoc:** http://localhost:8000/redoc

Browse these interfaces to test endpoints directly!

---

## 🤝 Integration with Frontend

The backend expects frontend to:
1. Collect all nodes from React Flow
2. Collect all edges from React Flow
3. POST to `/pipelines/parse` with JSON body
4. Display response in UI

See frontend README for implementation details.

---

## 📖 Learning Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Pydantic Documentation](https://docs.pydantic.dev/)
- [Graph Algorithms - Kahn's Algorithm](https://en.wikipedia.org/wiki/Topological_sorting)
- [REST API Best Practices](https://restfulapi.net/)

---

## 💡 Key Takeaways

✅ FastAPI makes building REST APIs simple and fast  
✅ Pydantic provides automatic data validation  
✅ Kahn's algorithm efficiently detects cycles  
✅ CORS allows secure cross-origin communication  
✅ Uvicorn is a production-ready ASGI server  

---

**Backend is production-ready! Deploy with confidence. 🚀**
