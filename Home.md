Welcome to the fusedwind wiki!

FUSED Wind Extension Proposals (FWEP)
* [FWEP1 Json/Dictionary type of I/O definition](https://github.com/FUSED-Wind/fusedwind/issues/74)
* [FWEP2 Probabilistic representation of the inputs outputs](https://github.com/FUSED-Wind/fusedwind/wiki/FWEP2)

# Improved Structural Parametrization

This section will described an extension to Fused-Wind for an improved structural parametrization. Eventually it will be distilled down to a set of well defined requirements for the code itself.

The major aim of this discussion is to extend the fused-wind framework to describe the internal cross section geometry for cross section.

## Some guiding points for code design

- Minimize the number of assumptions in writing code
- Minimize the amount of coupling with other parts of the code
- Each code unit should be comprehensive and focused.
    - It should only focus on one task
    - Do everything for that task and nothing more.
    - Multiple simple objects is better than large complicated objects

## Philosophical Discussion Points
1. Currently Fused wind only defines the full blade structure. However there should be a separate description for a cross section.

    1.1. This should be completely independent, such that there are no assumptions in either the whole blade or cross section description have no assumptions about the other parameter scheme.

    1.2. For down-stream compatibility there should be objects/routines to extract the cross section parametrization from the whole blade parametrization.

    1.3. For up-stream compatibility there should be objects/routines to build the whole blade description from a collection of cross section descriptions.

    1.4. There are read and write methods for loading and saving cross section descriptions.

    1.5. Code written to work with the cross section description should be automatically compatible through the compatibility routines to work with the whole blade description.

2. There are two components to a cross section description, the Outer Mould Line (OML) and the internal geometry.

    2.1. The OML is generally well defined (the outer surface of the blade). It is the one geometric description that is used in both the structural and aerodynamic calculations.

    2.2. The internal geometry is purely structural, thus less constrained. Accordingly the description should be more open, flexible and extensible so users are free.

3. The cross section description should support a range of complexities:

    3.1. The topology of the cross section (how many webs, spar caps, etc.) is defined by the users by passing dictionaries. Then Fused-Wind uses this to name the input parameters to OpenMDAO.

    3.2. A well defined description that can easily be interpreted. The idea here is multiple wrappers for multiple different analysis codes could be swapped in and out easily if they all use the same description. This will make the platform better for collaboration. With multiple similar tools integrated it would make the framework that much more valuable for the users.

    3.3. Open ended no assumption, completely user defined. Basically this is a list of floating point numbers. This assumes that the user of Fused-Wind wants a highly custom description that is nothing like the current descriptions. This will help make fused compatible for more models and extendible.

    3.4. Some intermediate descriptions between 3.2 and 3.3 could be incorporated with different levels of flexibility and definitions. They could be cascading, where fused wind passes the most open description, then one component unpacks that to the next most open and so-forth until it is in the final form.

4. The cross section is described by two groups materials and geometry.

    4.1 The cross section description should have a separate geometry and material descriptions. The topology describes what material is applied to what geometric entity.

    4.2 Material starts with a set of properties for one material (e.g. uniax). Then a second set of descriptions that describe a laminate. Both are treated as material databases.

    4.3. Geometric descriptions could be decomposed to scalar division points and points.

    4.4. These geometric entities could also be decomposed by what structure they describe (e.g. web1, shell, etc.)

5. The different specific descriptions should target certain specific analysis tools.

    5.1. The most simple could be based on a simple spar-cap thickness and width. With maybe a simple material model.

    5.2. One set of tools assume the cross section is a thin walled structures. The cross section is described by line base geometry and laminate description.

    5.3. Another set of tools is based on a high fidelity description where the full 2D geometry is described and all the materials.

    5.4. There should be routines/objects that translate between the different descriptions. So multi-fidelity analysis is supported.

6. The topology of a cross section should be able to change along the span.

    6.1. At the whole blade description there could be a collection of 'structures'. Then each structure has an s_start and s_end (the s variables are a design variable). Then the cross section description is based on all the structures that exist at a specific point.

    6.2. Span-wise division points could be defined along the span. Then within those intervals different topologies could be defined.

    6.3 The first (i.e. 6.1) is most flexible, imagine a leading edge and trailing edge ending at different span-wise locations, but there is ambiguity on which ends first. The second (i.e. 6.2) is better defined and may require less logic to translate between the whole blade and cross section.

7. All code entities have a pure python and OpenMDAO version

    7.1 For testing or cases where one does not want OpenMDAO to manage the data flows, every object should be implemented in pure python.

    7.2 A second analogous object is created that defines the OpenMDAO input/output and contains the original pure python object for the calculation.

## A specific description based on line based cross section

1. So the geometry is based on curves. The first curve is the OML. All other curves start from another curve (you cannot have disconnected geometry). So additional geometry starts with a curve, then a division point. The additional geometry could have a set of 'coords' to describe a change of shape. Then if the geometry is connected on the opposite end to geometry, thus the end-point is specified by a second curve and a second division point. Division points are described from [0-1] along a curve.

2. All different laminates are contained within a database. Then the different curves have regions. Then the regions are assigned what laminate exists there. There are division points that define where the different laminate descriptions start and begin on a curve. These division points are independent from the ones used to describe where geometry starts or ends, i.e. adding a web should not define a new region where material is defined.

### Python Code To Describe This:

    # A python dictionary to describe this cross section
    my_line_based_cross_section = {}
    #
    ## Starts with the drawing for the lines:
    # Now lets create the curves
    my_line_based_cross_section['curves'] = {}
    # The OML
    my_line_based_cross_section['curves']['oml'] = {}
    my_line_based_cross_section['curves']['oml']['start'] = None
    # This will define some coord DV's for the OML
    my_line_based_cross_section['curves']['oml']['coords'] = np.array([0.0,0.0,1.0,1.0,2.0,1.0]).reshape((3,2))
    my_line_based_cross_section['curves']['oml']['end'] = None
    # The straight line-web that ends on both ends
    my_line_based_cross_section['curves']['user_defined_name_1'] = {}
    my_line_based_cross_section['curves']['user_defined_name_1']['start'] = ('oml',0.2)
    my_line_based_cross_section['curves']['user_defined_name_1']['coords'] = None
    my_line_based_cross_section['curves']['user_defined_name_1']['end'] = ('oml',0.3)
    # A web that is only connected at the start
    my_line_based_cross_section['curves']['user_defined_name_2'] = {}
    my_line_based_cross_section['curves']['user_defined_name_2']['start'] = ('oml',0.4)
    my_line_based_cross_section['curves']['user_defined_name_2']['coords'] = np.array([3.0,3.0,4.0,4.0]).reshape((2,2))
    my_line_based_cross_section['curves']['user_defined_name_2']['end'] = None
    #
    # Lets define the materials for our material data base
    my_line_based_cross_section['material']=[ \
             ('material_1',1.0e6,0.7e6,2.4,etc.) \
             ('material_2',1.0e6,0.7e6,2.4,etc.) \
        ]
    #
    # Lets define some laminates for out material data base:
    my_line_based_cross_section['laminates']=[ \
             ['laminate_1', \
                 [mat_id_1,thick_1,angle_1,mat_id_2,thick_2,angle_2]],
             ['laminate_2', \
                 [mat_id_3,thick_1,angle_1,mat_id_4,thick_2,angle_2]],
        ]
    #
    # Lets define how the laminates are applied to the curves
    my_line_based_cross_section['curves']['oml']['regions']=[laminate_id_1,laminate_id_2]
    # This allowed for transition regions to be defined, where laminates are tapered
    my_line_based_cross_section['curves']['oml']['reg_dps']=[(0.0,0.4),(0.6,0.9)]               
    # - or - A simple DP's where the start at 0.0 and end at 1.0 are implied
    my_line_based_cross_section['curves']['oml']['reg_dps']=[0.5]
