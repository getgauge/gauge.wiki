# 21. Send separate response for step and hooks execution

## Status

Accepted

## Context

Messages are collected with step response after step execution. 
And now we are doing same with screenshot also

## Decision

Message and screenshot should be collect separately for step execution, before hook and after hook.

## Consequences

it might the cause of backward compatibility.

referring to [gauge screenshot](https://github.com/getgauge/gauge/issues/632)