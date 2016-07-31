# What are they

Espresso handles concurrency when using `AsyncTasks`. If we are using a different model to launch our background tasks, we need to tell Espresso when we are **idle**. That's when idling resources come handy.

## Register Custom Idling resources

```java
  @Before
  public void registerIntentServiceIdlingResource() {
    idlingResource = new RecyclerViewWithContentIdlingResource(activityRule.getActivity(), 
R.id.recycler_view, 12);
    Espresso.registerIdlingResources(idlingResource);
  }

  @After
  public void unregisterIntentServiceIdlingResource() {
    Espresso.unregisterIdlingResources(idlingResource);
  }
```

## Modify your test 

```java
  @Test public void showsEmptyCaseIfThereAreNoSuperHeroes() {
    onView(withId(R.id.recycler_view)).check(
            matches(recyclerViewHasItemCount(12)));
  }
```