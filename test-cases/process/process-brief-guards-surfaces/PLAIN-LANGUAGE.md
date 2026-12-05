# Test case in plain language

## Situation

Drafted spans and a Review brief are under Brief guards. Process records show different gate applications.

## Pass

- **Bias** applies to drafted spans and to Review briefs.  
- **Leak** applies to the Review brief (Worker-facing contamination), **not** to drafted spans.  
- A “Leak fail” on drafted spans alone is the wrong gate.

## Fail

- Leak required on drafted spans for approval  
- Bias not required on drafted spans  
- Treating drafted spans as a Worker brief for contamination  

## Not pass

Contamination-before-dispatch alone (`process-contamination-disposition`). Stance Neutrality preferred-terminal alone (`tc10`).
