# Summary
This is a collection of frequently asked questions. For more details, please explore the [official documentation](https://docs.activeloop.ai/en/latest/).

## Beginners
### Creating a Dataset in 2 minutes
Let's create a `hub.Dataset` to hold images. We start by defining a `hub.Schema`:

```python
from hub.schema import Image

my_schema = {
    "image": Image((28, 28, 3))
}
```
As you can see, we specify the "shape" of our images (in this case it is 28x28x3).

We then define a destination `dst`. Later on, we will push our dataset to this `dst`.
```python
dst = `mynameisvinn/foo`
```
Now that we have our schema `my_schema` and a destination `dst`, we can instantiate a `hub.Dataset` called `ds`. This object will be empty because we haven't populated it yet.
```python
import hub

n_samples = 100
ds = hub.Dataset(url, shape=(n_samples,), schema=my_schema)
```
Finally, let's populate it with dummy data:
```python
for i in range(len(ds)):
    ds["image", i] = np.ones((28, 28), dtype="uint8")
```

### Can I keep my dataset private?
Of course! If you have a dataset that you'd like to keep private (perhaps when dealing with sensitive data), you can create a private `hub.Dataset`:
```python
hub.Dataset(url='mynameisvinn/foo', public=False)  # private dataset
```

### How do I pull/download an existing dataset?
You can lazily fetch an existing dataset with:
```python
data = hub.load('activeloop/mnist')
X = data['images']
y = data['labels']
```
To find existing datasets, visit the [app](https://app.activeloop.ai/datasets/popular?tag=activeloop%2Fobjectron_camera). Some popular ones include `mnist` and `coco`

### How do I slice an existing dataset?
If you don't need the entire dataset (perhaps you only need a slice for exploratory data analysis), you can fetch a subset of the entire dataset.

Let's say we only want the first 100 samples of mnist. We can define the slice with:
```python
data = hub.load('activeloop/mnist')
slice = data['image', 0:100]  # define the slice
slice.compute()  # nothing is executed until compute is called
```
### Can I clone an existing dataset?
Cloning an existing `hub.Dataset` is straightforward:
```python
data = hub.load('activeloop/mnist')
clone = data.copy(dst_url='mynameisvinn/foobar')
```

### Would I run into trouble for sharing datasets?
It is your responsibility to determine whether you have permission to use the dataset under the dataset's license.

## Proficient Users
### How do I prepare a `hub.Dataset` for use with PyTorch?
Because `hub.Dataset` store data as tensors, you can easily convert data in hub format to something that can be consumed by a PyTorch Dataloader (eg `torch.utils.data.DataLoader`).
```python
data = hub.load('activeloop/mnist')
pyt_data = data.to_pytorch()
torch.Dataloader(pyt_data)
```
In this exactly, `pyt_data` is similar in concept to a dataset.

Note: Pay special attention to data types, as data dtype needs to match model dtype.
### How can I speed up my transforms?
Applying operations to a dataset (eg resizing a collection of images) is an "embarrassingly parallel" task that can take advantage of multiprocessing.

You can enable multiprocessing or multithreading in transforms with:
```python
@hub.transform(schema=my_schema, scheduler="processed", workers=2)
def my_transform(x):
   ...
```
Note that for some instances (particularly for io operations such as uploading a `hub.Dataset`), multithreading on a single core might be faster than multiprocessing (due to GIL contention/scheduling).