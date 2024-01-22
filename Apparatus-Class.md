**durability**: 0 means run down. 100 means brand new. Decreases over time, and when small accidents happen.

**baseDanger**: base probability of this apparatus causing an accident every turn.

**idealProduction**: production of resources every turn when currentWorker is equal to idealWorker.

**idealConsumption**: consumption of resources every turn when currentWorker is equal to idealWorker. Resources are removed from the place inventory.

**idealAbsorption**: absorption of resources from atmosphere every turn when currentWorker is equal to idealWorker. Resources are removed from floatingResources under GameState.

**idealDistribution**: distribution of resources to marker every turn when currentWorker is equal to idealWorker. Resources are moved from the place inventory to marketResources under GameState.

**idealWorker**: number of workers which minimizes probability of accident and maximizes production per worker.

**currentWorker**: number of workers currently in the place. This does not include characters.

**currentProduction**: read-only property of current production rate of resources, calculated from the above.

**currentConsumption**: read-only property of current consumption rate of resources, calculated from the above.

**currentAbsorption**: read-only property of current absorption rate of resources, calculated from the above.

**currentDistribution**: read-only property of current distribution rate of resources, calculated from the above.

**currentDanger**: read-only property of current probability of this apparatus causing an accident every turn. Increases when there are more or less workers than idealWorker.

**currentGraveDanger**: read-only property of current probability of this apparatus causing a grave accident every turn. Zero when currentWorker is equal to idealWorker. Increases when there are more or less workers than idealWorker.
