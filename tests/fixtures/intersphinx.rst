Remote API
==========

.. gql:enum:: Season

    .. gql:enum:value:: WINTER

.. gql:input:: Filter

    .. gql:input:field:: text: String

.. gql:interface:: Node

    .. gql:interface:field:: id: ID

.. gql:type:: Product

    .. gql:type:field:: name: String

.. gql:schema::

    .. gql:type:: Game

        .. gql:type:field:: score: Int

.. gql:schema::
    :name: shop

    .. gql:enum:: Color

        .. gql:enum:value:: RED
