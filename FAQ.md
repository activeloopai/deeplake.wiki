## Dataset
Once you've created a `hub.Dataset` called `ds`:
```python
ds["image", 5] = np.random.uniform((100, 100))
```

## Can I keep my dataset private?
Of course! When you create a hub.Dataset object:
```python
hub.Dataset(url='foo', public=False)  # private dataset
```

## How do I pull/download an existing dataset?
You can lazily fetch an existing dataset with:
```python
data = hub.load('activeloop/mnist')
```

## How do I convert a Hub Dataset for use with PyTorch?
```python
data = hub.load('activeloop/mnist')
pyt_data = data.to_pytorch()
torch.Dataloader(pyt_data)
```
## How do I fetch a slice of an existing dataset?
You can lazily fetch an existing dataset with:
```python
data = hub.load('activeloop/mnist')
slice = data['image', 0].compute()  # nothing is executed until compute is called
```

## Can I clone an existing dataset?
To clone an existing data:
```python
data = hub.load('activeloop/mnist')
clone = data.copy(dst_url='mynameisvinn/foobar'
```