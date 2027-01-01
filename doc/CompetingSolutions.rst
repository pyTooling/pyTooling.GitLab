.. _COMPETITORS:

Competing Solutions
###################

Each feature group has competitors solving a part of its task; none of them reads pipeline files and pipeline runs
into one model, which a Sphinx domain and the visualizations build on.

A pipeline becomes a trace by the :gh:`GitLab receiver
<open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/gitlabreceiver>` of the OpenTelemetry Collector,
fed by GitLab's webhooks.


.. _COMPETITORS/Domain:

Pipeline Documentation
**********************

.. _COMPETITORS/Domain/gitlab-ci-docs:

gitlab-ci-docs
==============

Source: :gh:`gitlab-ci-docs <martin356/gitlab-ci-docs>`, on PyPI as
`gitlab-ci-docs <https://pypi.org/project/gitlab-ci-docs/>`__, compared to the :ref:`glci domain <GLCI>`.

.. rubric:: Disadvantages

* A command line program writing an HTML table of the ``workflow`` section's variables into a :file:`README.md`, not
  a part of a Sphinx build.
* A variable's type, options and whether it is required are written as a comment of its own format behind the
  variable, not taken from GitLab's ``spec:inputs`` or a variable's ``description`` and ``options``.

.. rubric:: Advantages

* The :file:`README.md` is rendered by GitLab itself, next to the pipeline file.
