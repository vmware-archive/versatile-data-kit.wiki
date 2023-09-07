We have the following requirements for creating a unified abstraction for tracking progress that can be customized based on the environment (CLI, notebook, cloud logging) . 


* The abstraction should support multi step operations. Different steps are started and ended multiple times . 
* The abstraction should support hierarchical operations. A Step can start a another long running operation (e.g a DAG sub-jobs)
* The abstraction should support operations running concurrently. For example multiple sub-jobs started in a DAG can run concurrently. 
* The abstraction should support operations running in background threads. When you send data for ingestion, that data is processed in background while the job continue with other operations 
* The abstraction should allow for the total to change. E.g when we are ingesting data the total number of objects being ingested is changed as user adds new and new ones. 
* (Optional) The abstraction can be extended to send metrics to file or to API service  about the state of operations running by the framework. 




```
from threading import Lock
from typing import List, Dict

class ProgressTracker:
    def __init__(self, title: str, parent: 'ProgressTracker', total_iterations: int, strategy: ProgressStrategy):
        self._title = title
        self._parent = parent
        self._children: List['ProgressTracker'] = []
        self._metrics: Dict[str, float] = {}
        self._total_iterations = total_iterations
        self._steps = {}
        self._strategy = strategy
        self._lock = Lock()

    def start(self, step_name: str):
        with self._lock:
            self._steps[step_name] = "started"
        self._strategy.start(step_name)

    def end(self, step_name: str):
        with self._lock:
            self._steps[step_name] = "ended"
        self._strategy.end(step_name)

    def update_progress(self, iterations: int):
        self._strategy.update_progress(iterations)

    def new_tracker(self, title: str, total_iterations: int, strategy: ProgressStrategy):
        with self._lock:
            child = ProgressTracker(title, self, total_iterations, strategy)
            self._children.append(child)
        return child

    def track_progress(self, key: str, value: float):
        with self._lock:
            self._metrics.update({key: value})

    def update_total_iterations(self, new_total: int):
        with self._lock:
            self._total_iterations = new_total

```
```
from abc import ABC, abstractmethod

class ProgressStrategy(ABC):
    
    @abstractmethod
    def start(self, step_name: str):
        pass

    @abstractmethod
    def end(self, step_name: str):
        pass
    
    @abstractmethod
    def update_progress(self, iterations: int):
        pass
```

now we can implement strategies for terminal (tqdm) , notebook, cloud : 

```
class TqdmProgressStrategy(ProgressStrategy):

class NotebookProgressStrategy(ProgressStrategy):
    pass

class CloudLoggingProgressStrategy(ProgressStrategy):
    pass
```

For example: 

```
from tqdm import tqdm
from threading import Lock

# Implement TqdmProgressStrategy
class TqdmProgressStrategy(ProgressStrategy):
    def __init__(self, total_iterations):
        self._progress = tqdm(total=total_iterations)
        
    def start(self, step_name: str):
        print(f"Starting: {step_name}")

    def end(self, step_name: str):
        print(f"Ended: {step_name}")

    def update_progress(self, iterations: int):
        self._progress.update(iterations)

# Implement NotebookProgressStrategy
class NotebookProgressStrategy(ProgressStrategy):
    def start(self, step_name: str):
        # Jupyter Notebook specific progress start logic
        pass

    def end(self, step_name: str):
        # Jupyter Notebook specific progress end logic
        pass
    
    def update_progress(self, iterations: int):
        # Jupyter Notebook specific progress update logic
        pass

# Implement CloudLoggingProgressStrategy
class CloudLoggingProgressStrategy(ProgressStrategy):
    def start(self, step_name: str):
        # Cloud specific logging for start
        pass

    def end(self, step_name: str):
        # Cloud specific logging for end
        pass
    
    def update_progress(self, iterations: int):
        # Cloud specific logging for progress update
        pass

# Example usage
if __name__ == "__main__":
    # Initialize a TqdmProgressStrategy
    tqdm_strategy = TqdmProgressStrategy(100)
    
    # Initialize the tracker
    tracker = ProgressTracker("Main Task", None, 100, tqdm_strategy)
    
    # Start a step and update progress
    tracker.start("Step 1")
    tracker.update_progress(20)
    tracker.end("Step 1")
```