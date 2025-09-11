# Topic Choice 2

## Possible ideas:
**1. Malware Behavior Graph Generator.**  
* Runs suspicious binaries in a sandbox.  
* Extracts system calls, network traffic, and registry changes.  
* Converts activity into a graph (nodes = actions, edges = dependencies).  
* Uses graph algorithms to detect families or common behavior.
  
**2. Adversarial ML Defense System**  
* Builds a model that detects adversarial inputs against ML-based intrusion detection systems.
* Combines deep learning with defensive techniques like input sanitization or anomaly scoring.

**3. Network Traffic Anomaly Detector**  
* Uses deep learning (autoencoders, LSTMs) to model "normal" traffic patterns.
* Flags deviations in real time (could spot C2 traffic, data exfiltration).
* Emphasis on scalability with big data frameworks (Kafka, Spark).  

**4. Privacy-Preserving Threat Sharing** 
* Build a system that allows organizations to share threat intel (IP, malware signatures) without revealing sensitive internal data.
* Could use techniques like homomorphic encryption or federated learning.  