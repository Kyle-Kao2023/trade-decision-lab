# Trade Decision Lab

A Python research prototype for two trading decisions: when to reject an entry and when to reduce an open position. The project separates market checks, forecast inputs and execution rules so each decision can be inspected independently.

## Decision paths

| Request | What to inspect |
| --- | --- |
| `POST /decide/enter` | The [entry reasoner](services/decision/decision/reasoner.py) checks volatility, signal agreement, liquidity and event timing. It records rejection reasons and evaluates how sensitive a proposed position is to changes in the inputs. |
| `POST /decide/exit` | The [exit logic](services/decision/execution/mpc_exit.py) combines signals into an urgency score and maps it to an action and position adjustment. |

Start with the [bullish, bearish and volatility rejection examples](services/decision/schemas/examples.py). Compare them with the [gate implementations](services/decision/gates/) and [default thresholds](configs/default.yaml). The thresholds are configuration choices. Their predictive value has yet to be established.

## Model status

| Component | Implementation in this checkout |
| --- | --- |
| Causal-temporal factor graph (CTFG) and quantile risk estimates | The entry reasoner imports `services.decision.models.ctfg` and `services.decision.models.quantile`. Both modules are missing, which blocks API startup. The separate [CTFG example](services/decision/brains/ctfg.py) returns constants. |
| xLSTM / state-space sequence model | [Sequence inference](services/decision/brains/xlstm.py) returns fixed probabilities and time-to-hit values. |
| Conformal calibration and Bayesian online change-point detection | [Risk bounds](services/decision/brains/conformal.py) use an input or default value. The [hazard function](services/decision/brains/hazard_exit.py) returns a constant. |
| YOLO / DETR and FinGPT | The [vision service](services/vision/app.py) samples random detections. The [language model interface](services/decision/brains/llm_reasoner.py) returns a fixed rationale. |
| Elastic Net, LightGBM, CQL, IQL and PPO | The [imitation and reinforcement learning modules](services/decision/learner/) declare training functions with empty bodies. |

The separate [example pipeline](services/decision/decision/pipeline.py) always passes its [gate check](services/decision/decision/gates.py). Its scores and decisions are useful for tracing data flow only.

## Development

Use Python 3.11 or later in a virtual environment. From the repository root, install the dependencies and inspect test collection.

```bash
python -m pip install -r requirements.txt
python -m pytest --collect-only tests
```

Tests that import the API require the missing model modules. See [gate tests](tests/test_gates.py) and [exit scenarios](tests/test_hazard_and_mpc.py) for the intended behavior. No out-of-sample performance or live execution results are reported here.
