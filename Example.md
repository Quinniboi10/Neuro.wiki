This code is a main function to train a NN on the MNIST handwriting dataset.  

```cpp
#include "learner.h"
#include "io.h"

int main() {
    // Make a network with 784 inputs and 10 outputs
    Network net(28 * 28, 10, SOFTMAX);
    // Add a layer using ReLU
    net.addLayer(64, RELU);
    // After all layers are added, initialize the network
    net.init();

    // Make the dataloader, optimizer, and LR schedule
    ImageDataLoader dataloader("../datasets/MNIST/", 128, 0.9, 12, 28, 28);
    optimizers::Adam optimizer(net);
    lrSchedules::ConstantLR lrSchedule(0.0001);

    // Make the learner and train for 5 epochs
    Learner learner(net, dataloader, optimizer, MSE);
    learner.learn(lrSchedule, 5);

    // Save the weights to a file
    saveWeights("../networks/net.bin", net);
}
```