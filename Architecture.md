# Views

It is necessary to decouple view from logic.
Therefore a view should only be used to render input data.

It was decided to implement an onion-like architecture.
Layers shall be delimited by appropriate protocols.
At the beginning only a protocol to the DB is available.
Later on protocols are added when domain logic is actually being executed.

