1. Remove the function from the `com.ibm.wala.cast.python.parser.AbstractParser.defaultImportNames` array. If it exists here and you don't remove it, nothing will happen when you add the summary (see below).
1. Add it to `com.ibm.wala.cast.python.ipa.summaries.BuiltinFunctions.builtinFunctions` map. That will create an IR for method so as long as it's not a "default import" (see above).

## Empty Points-To Sets Usually Mean Missing Modeling

When a tensor operand or an operation's result has an empty points-to set (PTS), that is typically a symptom of a modeling gap, not an inherent analysis limitation. Common causes: an API with no summary, a summary body that does not model the relevant dataflow, or a summary whose allocated result does not establish a PTS that survives the synthetic-method return (so the value cannot flow through containers such as dict subscripts). Treat an empty PTS as a bug to model or fix, not a behavior to work around.

The parallel `TensorTypeAnalysis` can still type a variable whose PTS is empty; the two systems are independent, so check the `TensorTypeAnalysis` seeding path as well, not just the PTS.