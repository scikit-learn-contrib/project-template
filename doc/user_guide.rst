.. title:: User guide : contents

.. _user_guide:

==========
User Guide
==========

Estimator
---------

The central piece of transformer, regressor, and classifier is
:class:`sklearn.base.BaseEstimator`. All estimators in scikit-learn are derived
from this class. In more details, this base class enables to set and get
parameters of the estimator. It can be imported as::

    >>> from sklearn.base import BaseEstimator

Once imported, you can create a class which inherits from this base class::

    >>> class MyOwnEstimator(BaseEstimator):
    ...     pass

Transformer
-----------

Transformers are scikit-learn estimators which implement a ``transform`` method.
The use case is the following:

* at ``fit``, some parameters can be learned from ``X`` and ``y``;
* at ``transform``, `X` will be transformed, using the parameters learned
  during ``fit``.

.. _mixin: https://en.wikipedia.org/wiki/Mixin

In addition, scikit-learn provides a
mixin_, i.e. :class:`sklearn.base.TransformerMixin`, which
implements the combination of ``fit`` and ``transform`` called ``fit_transform``.

One can import the mixin class as::

    >>> from sklearn.base import TransformerMixin

Therefore, when creating a transformer, you need to create a class which
inherits from both :class:`sklearn.base.BaseEstimator` and
:class:`sklearn.base.TransformerMixin`. The scikit-learn API imposed ``fit`` to
**return ``self``**. The reason is that it allows to pipeline ``fit`` and
``transform`` imposed by the :class:`sklearn.base.TransformerMixin`. The
``fit`` method is expected to have ``X`` and ``y`` as inputs. Note that
``transform`` takes only ``X`` as input and is expected to return the
transformed version of ``X``.

The function :func:`sklearn.utils.validation.validate_data` checks the input data. In
``fit``, it also stores the number of features in ``n_features_in_`` and, if ``X`` is a
dataframe, the names of the features in ``feature_names_in_``. In the other methods,
pass ``reset=False`` to check that ``X`` is consistent with the data seen in ``fit``::

    >>> from sklearn.utils.validation import check_is_fitted, validate_data
    >>> class MyOwnTransformer(TransformerMixin, BaseEstimator):
    ...     def fit(self, X, y=None):
    ...         validate_data(self, X)
    ...         return self
    ...     def transform(self, X):
    ...         check_is_fitted(self)
    ...         return validate_data(self, X, reset=False)

An estimator is considered fitted when it has at least one attribute ending with an
underscore, such as ``n_features_in_``. A scikit-learn ``pipeline`` raises an error if
its last step is not fitted.

We build a basic example to show that our :class:`MyOwnTransformer` is working
within a scikit-learn ``pipeline``::

    >>> from sklearn.datasets import load_iris
    >>> from sklearn.pipeline import make_pipeline
    >>> from sklearn.linear_model import LogisticRegression
    >>> X, y = load_iris(return_X_y=True)
    >>> pipe = make_pipeline(MyOwnTransformer(),
    ...                      LogisticRegression(random_state=10,
    ...                                         solver='lbfgs'))
    >>> pipe.fit(X, y)  # doctest: +ELLIPSIS
    Pipeline(...)
    >>> pipe.predict(X)  # doctest: +ELLIPSIS
    array([...])

Predictor
---------

Regressor
~~~~~~~~~

Similarly, regressors are scikit-learn estimators which implement a ``predict``
method. The use case is the following:

* at ``fit``, some parameters can be learned from ``X`` and ``y``;
* at ``predict``, predictions will be computed using ``X`` using the parameters
  learned during ``fit``.

In addition, scikit-learn provides a mixin_, i.e.
:class:`sklearn.base.RegressorMixin`, which implements the ``score`` method
which computes the :math:`R^2` score of the predictions.

One can import the mixin as::

    >>> from sklearn.base import RegressorMixin

Therefore, we create a regressor, :class:`MyOwnRegressor` which inherits from
both :class:`sklearn.base.BaseEstimator` and
:class:`sklearn.base.RegressorMixin`. The method ``fit`` gets ``X`` and ``y``
as input and should return ``self``. It should implement the ``predict``
function which should output the predictions of your regressor::

    >>> import numpy as np
    >>> class MyOwnRegressor(RegressorMixin, BaseEstimator):
    ...     def fit(self, X, y):
    ...         validate_data(self, X, y)
    ...         return self
    ...     def predict(self, X):
    ...         check_is_fitted(self)
    ...         X = validate_data(self, X, reset=False)
    ...         return np.mean(X, axis=1)

We illustrate that this regressor is working within a scikit-learn pipeline::

    >>> from sklearn.datasets import load_diabetes
    >>> X, y = load_diabetes(return_X_y=True)
    >>> pipe = make_pipeline(MyOwnTransformer(), MyOwnRegressor())
    >>> pipe.fit(X, y)  # doctest: +ELLIPSIS
    Pipeline(...)
    >>> pipe.predict(X)  # doctest: +ELLIPSIS
    array([...])

Since we inherit from the :class:`sklearn.base.RegressorMixin`, we can call
the ``score`` method which will return the :math:`R^2` score::

    >>> pipe.score(X, y)  # doctest: +ELLIPSIS
    -3.9...

Classifier
~~~~~~~~~~

Similarly to regressors, classifiers implement ``predict``. In addition, they
output the probabilities of the prediction using the ``predict_proba`` method:

* at ``fit``, some parameters can be learned from ``X`` and ``y``;
* at ``predict``, predictions will be computed using ``X`` using the parameters
  learned during ``fit``. The output corresponds to the predicted class for each sample;
* ``predict_proba`` will give a 2D matrix where each column corresponds to the
  class and each entry will be the probability of the associated class.

In addition, scikit-learn provides a mixin, i.e.
:class:`sklearn.base.ClassifierMixin`, which implements the ``score`` method
which computes the accuracy score of the predictions.

One can import this mixin as::

    >>> from sklearn.base import ClassifierMixin

Therefore, we create a classifier, :class:`MyOwnClassifier` which inherits
from both :class:`sklearn.base.BaseEstimator` and
:class:`sklearn.base.ClassifierMixin`. The method ``fit`` gets ``X`` and ``y``
as input and should return ``self``. It should implement the ``predict``
function which should output the class inferred by the classifier.
``predict_proba`` will output some probabilities instead::

    >>> class MyOwnClassifier(ClassifierMixin, BaseEstimator):
    ...     def fit(self, X, y):
    ...         X, y = validate_data(self, X, y)
    ...         self.classes_ = np.unique(y)
    ...         return self
    ...     def predict(self, X):
    ...         check_is_fitted(self)
    ...         X = validate_data(self, X, reset=False)
    ...         indices = np.random.randint(0, self.classes_.size, size=X.shape[0])
    ...         return self.classes_[indices]
    ...     def predict_proba(self, X):
    ...         check_is_fitted(self)
    ...         X = validate_data(self, X, reset=False)
    ...         pred = np.random.rand(X.shape[0], self.classes_.size)
    ...         return pred / np.sum(pred, axis=1)[:, np.newaxis]

We illustrate that this classifier is working within a scikit-learn pipeline::

    >>> X, y = load_iris(return_X_y=True)
    >>> pipe = make_pipeline(MyOwnTransformer(), MyOwnClassifier())
    >>> pipe.fit(X, y)  # doctest: +ELLIPSIS
    Pipeline(...)

Then, you can call ``predict`` and ``predict_proba``::

    >>> pipe.predict(X)  # doctest: +ELLIPSIS
    array([...])
    >>> pipe.predict_proba(X)  # doctest: +ELLIPSIS
    array([...])

Since our classifier inherits from :class:`sklearn.base.ClassifierMixin`, we
can compute the accuracy by calling the ``score`` method::

    >>> pipe.score(X, y)  # doctest: +ELLIPSIS
    0...

Feature names and dataframe output
----------------------------------

A transformer defining ``get_feature_names_out`` can return dataframes using the
``set_output`` method. When there is one output feature per input feature,
:class:`sklearn.base.OneToOneFeatureMixin` implements ``get_feature_names_out``
for you::

    >>> from sklearn.base import OneToOneFeatureMixin
    >>> class MyOneToOneTransformer(OneToOneFeatureMixin, MyOwnTransformer):
    ...     pass
    >>> X, y = load_iris(return_X_y=True, as_frame=True)
    >>> transformer = MyOneToOneTransformer().set_output(transform="pandas")
    >>> transformer.fit_transform(X).columns.equals(X.columns)
    True

Estimator tags
--------------

The tags describe the capabilities of an estimator, for instance if it accepts sparse
matrices. scikit-learn uses them to select the common tests to run and checks that some
of them are correct. Override ``__sklearn_tags__`` to change the default values::

    >>> from sklearn.utils import get_tags
    >>> class MySparseTransformer(MyOwnTransformer):
    ...     def fit(self, X, y=None):
    ...         validate_data(self, X, accept_sparse=True)
    ...         return self
    ...     def transform(self, X):
    ...         check_is_fitted(self)
    ...         return validate_data(self, X, accept_sparse=True, reset=False)
    ...     def __sklearn_tags__(self):
    ...         tags = super().__sklearn_tags__()
    ...         tags.input_tags.sparse = True
    ...         return tags
    >>> get_tags(MySparseTransformer()).input_tags.sparse
    True

Refer to the `scikit-learn documentation
<https://scikit-learn.org/stable/developers/develop.html#estimator-tags>`__ for the
available tags.

.. _sklearn_compat:

Supporting several scikit-learn versions
----------------------------------------

.. _sklearn-compat: https://github.com/sklearn-compat/sklearn-compat
.. _SPEC 0: https://scientific-python.org/specs/spec-0000/

This template follows `SPEC 0`_: it supports the Python versions released in the last 3
years and the versions of the core packages, such as NumPy and scikit-learn, released in
the last 2 years.

Some of the scikit-learn developer tools change between these versions. sklearn-compat_
provides them with the same behaviour for all versions. You only need to change the
import, by replacing ``sklearn`` by ``sklearn_compat``::

    >>> from sklearn_compat.utils.validation import validate_data

The template uses it to import ``validate_data`` and ``parametrize_with_checks``. This is
an example: both are available in scikit-learn for all the versions supported by the
template. sklearn-compat_ becomes necessary when you support older versions or when you
use tools that differ between the supported versions.

Note that each release of sklearn-compat_ sets a maximum scikit-learn version. Your
package can only be installed with a new scikit-learn version once a compatible release
of sklearn-compat_ is available.

If you do not need it, replace ``sklearn_compat`` by ``sklearn`` in the imports and
remove ``sklearn-compat`` from the dependencies in `pyproject.toml`.
