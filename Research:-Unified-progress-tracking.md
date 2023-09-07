We have the following requirements for creating a unified abstraction for tracking progress that can be customized based on the environment (CLI, notebook, cloud logging) . 


* The abstraction should support multi step operations. Different steps are started and ended multiple times . 
* The abstraction should support hierarchical operations. A Step can start a another long running operation (e.g a DAG sub-jobs)
* The abstraction should support operations running concurrently (that is multiple tasks are started and keep progressing concurrently - in the same thread). For example, multiple sub-jobs started in a DAG can run concurrently (this is not multiple threads)
* The abstraction should support operations running in background threads. When you send data for ingestion, that data is processed in background while the job continue with other operations. 
* The abstraction should allow for the total to change. E.g when we are ingesting data the total number of objects being ingested is changed as user adds new and new ones. 
* Performance overhead should be minimal as this may be called millions of times (e.g for each ingested row in a payload)
* (Optional) The abstraction can be extended to send metrics to file or to API service  about the state of operations running by the framework. 




```
from threading import Lock
from typing import List, Dict

class ProgressTracker:
    def __init__(self, title: str, parent: 'ProgressTracker', strategy: ProgressStrategy, total_iterations: int = 0):
        self._title = title
        self._parent = parent
        self._children: List['ProgressTracker'] = []
        self._metrics: Dict[str, float] = {}
        self._total_iterations = total_iterations
        self._strategy = strategy

    def start(self):
        self._strategy.start()


    def end(self):       
        self._strategy.end()

    def __enter__(self):
        self.start()

    def __exit__(self):
        self.end()

    def update_progress(self, iterations: int):
        self._strategy.update (iterations)
        if self._parent:
            # if the child tracker is in separate thread , this may
            # may be multi-thread call but we can assume strategy.update is thread safe. the other won't matter
            self._parent.update_progress(iterations)

    def new_tracker(self, title: str, total_iterations: int) -> ProgressTracker:
        child = ProgressTracker(title, self, total_iterations, self._strategy)
        self._children.append(child)
        self._total_iterations += total_iterations
        return child

    def track_progress(self, key: str, value: float):
        self._metrics[key] = value

    def get_metrics(self):
        return self._metrics.copy()


 
```

```
from abc import ABC, abstractmethod

class ProgressStrategy(ABC):
    
    @abstractmethod
    def start(self):
        pass

    @abstractmethod
    def end(self):
        pass
    
    @abstractmethod
    def update (self, iterations: int):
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

class TqdmProgressStrategy(ProgressStrategy):
    def __init__(self, total_iterations):
        self._progress = tqdm(total=total_iterations)
        
    def start(self):
        pass 

    def end(self, step_name: str):
        self._progress.close() 

    def update(self, iterations: int):
        self._progress.update(iterations)
 
if __name__ == "__main__":
    with ProgressTracker("Main Task", None, 100, TqdmProgressStrategy(100)) as tracker:
        tracker.update(50)
        with ProgressTracker("Main Task", None, 10, TqdmProgressStrategy(100)) as step_tracker: 
             step_tracker.update(10)
        tracker.update(50)
```