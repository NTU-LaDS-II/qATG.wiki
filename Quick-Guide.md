# qATG Quick Guide
v. Jan.2022
Authors: ...

## I. Introduction
qATG is an open-source project based on "cite" and "cite". It automatic generates a test configuration (which is a list of quantum gates) based on the quantum circuit size, quantum circuit basis gate set, and quantum circuit faults that are given by the user.
[The github link is here](https://github.com/MartianSheep/quantum-ATG).

## II. Quick Start
This guide leads you to generate your first test configuration.
### Declare Faults
First we need to declare our target faults. Every fault should be express as a class, which inherits the class ```qatgFault```. Here is a minimum example:
```python=
import qiskit.circuit.library as qGate
from qatgFault import qatgFault

class myUFault(qatgFault):
	def __init__(self, qubit):
		super(myUFault, self).__init__(gateType = qGate.UGate, qubit = qubit)

	def getOriginalGateParameters(self):
		return [0, 0, 0]

	def createFaulty(self, params):
		return qGate.UGate(*[param + 0.1 for param in params])
```
### Generate Test Templates

## III. Detailed Arguments

## IV. Method of qATG

## V. Appendix

