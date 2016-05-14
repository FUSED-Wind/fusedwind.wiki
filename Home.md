Welcome to the fusedwind wiki!

FUSED Wind Extension Proposals (FWEP)
* [FWEP1 Json/Dictionary type of I/O definition](https://github.com/FUSED-Wind/fusedwind/issues/74)
* [FWEP2 Probabilistic representation of the inputs outputs](https://github.com/FUSED-Wind/fusedwind/wiki/FWEP2)

# Improved Structural Parametrization

This section will described an extension to Fused-Wind for an improved structural parametrization. Eventually it will be distilled down to a set of well defined requirements for the code itself.

The major aim of this discussion is to extend the fused-wind framework to describe the internal cross section geometry for cross section.

Some guiding points:

- Minimize the number of assumptions in writing code
- Minimize the amount of coupling with other parts of the code
- Each code unit should be comprehensive and focused.
    - It should only focus on one task
    - Do everything for that task and nothing more.
    - Multiple simple objects is better than large complicated objects

Here are the discussion points:

1. The airfoil surface coordinate should go from 0 to 1 for the whole profile.

2. Currently Fused wind only defines the full blade structure. However there should be a separate description for a cross section.

    2.1. This should be completely independent, such that there are no assumptions in either the whole blade or cross section description have no assumptions about the other parameter scheme.

    2.2. For down-stream compatibility there should be objects/routines to extract the cross section parametrization from the whole blade parametrization.

    2.3. For up-stream compatibility there should be objects/routines to build the whole blade description from a collection of cross section descriptions.

    2.4. There are read and write methods for loading and saving cross section descriptions.

    2.5. Code written to work with the cross section description should be automatically compatible through the compatibility routines to work with the whole blade description.

3. There are two components to a cross section description, the Outer Mould Line (OML) and the internal geometry.

    3.1. The OML is generally well defined (the outer surface of the blade). It is the one geometric description that is used in both the structural and aerodynamic calculations.

    3.2. The internal geometry is purely structural, thus less constrained. Accordingly the description should be more open, flexible and extensible so users are free.

4. The cross section description should support a range of complexities:

    4.1. The topology of the cross section (how many webs, spar caps, etc.) is defined by the users by passing dictionaries. Then Fused-Wind uses this to name the input parameters to OpenMDAO.

    4.2. A well defined description that can easily be interpreted. The idea here is multiple wrappers for multiple different analysis codes could be swapped in and out easily if they all use the same description. This will make the platform better for collaboration. With multiple similar tools integrated it would make the framework that much more valuable for the users.

    4.3. Open ended no assumption, completely user defined. Basically this is a list of floating point numbers. This assumes that the user of Fused-Wind wants a highly custom description that is nothing like the current descriptions. This will help make fused compatible for more models and extendible.

    4.4. Some intermediate descriptions between 4.2 and 4.3 could be incorporated with different levels of flexibility and definitions. They could be cascading, where fused wind passes the most open description, then one component unpacks that to the next most open and so-forth until it is in the final form.

5. The cross section is described by two groups materials and geometry.

    5.1 The cross section description should have a separate geometry and material descriptions. The topology describes what material is applied to what geometric entity.

    5.2 Material starts with a set of properties for one material (e.g. uniax). Then a second set of descriptions that describe a laminate. Both are treated as material databases.

    5.3. Geometric descriptions could be decomposed to scalar division points and points.

    5.4. These geometric entities could also be decomposed by what structure they describe (e.g. web1, shell, etc.)

6. The different specific descriptions should target certain specific analysis tools.

    6.1. The most simple could be based on a simple spar-cap thickness and width. With maybe a simple material model.

    6.2. One set of tools assume the cross section is a thin walled structures. The cross section is described by line base geometry and laminate description.

    6.3. Another set of tools is based on a high fidelity description where the full 2D geometry is described and all the materials.

    6.4. There should be routines/objects that translate between the different descriptions. So multi-fidelity analysis is supported.

7. The topology of a cross section should be able to change along the span.

    7.1. At the whole blade description there could be a collection of 'structures'. Then each structure has an s_start and s_end (the s variables are a design variable). Then the cross section description is based on all the structures that exist at a specific point.

    7.2. Span-wise division points could be defined along the span. Then within those intervals different topologies could be defined.

    7.3 The first (i.e. 7.1) is most flexible, imagine a leading edge and trailing edge ending at different span-wise locations, but there is ambiguity on which ends first. The second (i.e. 7.2) is better defined and may require less logic to translate between the whole blade and cross section.

8. 