This page has the purpose to set a common style and convention for the different functions in the repo. Each function will be divided into a total of four main scrips, each one for a common task. These scrips will be
- [ ] [heem](https://github.com/LucianoPereiraValenzuela/HEEM/wiki/HEEM-functions-i-o-convention/_edit#heem)
- [ ] [grouping](https://github.com/LucianoPereiraValenzuela/HEEM/wiki/HEEM-functions-i-o-convention/_edit#grouping)
- [ ] `utils`
- [ ] `vqe`


# heem
- [ ] circuit_factory

    Inputs: 

- [ ] compute_diagonals
- [ ] compute_diagonals_single

# grouping
In all the internal functions, the Pauli labels will be passed as a numpy array of integers. The shape of the matrix is (n, N), where n is the total number of Pauli strings, and N is the number of qubits. The Pauli labels are encoded with numbers following the convention: I → 0, X → 1, Y → 2, Z → 3. 

The two main grouping functions are:
- [X] `grouping_tpb`
- [X] `grouping_entangled`

The first one use only qubit-wise measurements, i.e., one-qubit measurements. On the other hand, the second function uses entangled measurements to reduce the total number of groups. Both functions have as an argument the Pauli labels to be grouped. Optionally, for the entangled measurements, `connectivity` can be provided to ensure two-qubit measurements between well-connected qubits in a real device. By default, an all-to-all chip is assumed.

Furthermore, three tests can be used to ensure that the grouping has been done correctly.
- [X] `test_grouping_paulis` _(Pauli labels are measured just one time)_
- [X] `test_grouping_measurements` _(Grouped Paulis are compatible with the measurements in that group)_
- [X] `test_connectivity` _(Entangled measurements are performed over well-connected qubits)_

Finally, the class `Grouping` gather all the above functions implemented in a user-friendly way. 
