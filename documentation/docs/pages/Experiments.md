# ACCESS-CM3 Experiments

The below lists key experiments that are being used to improve, evaluate and drive development for CM3. We welcome scientific and technical feedback on these runs. If you would like to get involved in evaluation of these runs, see instructions [here](https://github.com/acCESS-Community-Hub/access-cm3-paper-1/) and an overview [here](/contributing/#help-us-evaluate-and-improve-applications-of-cm). 

The below data is from unreleased configurations, and there is no guarantee that it will be available or re-producible long-term. Note that all experiments use constant forcing and that year numbers are essentially meaningless.

In CM3 experiments ocean initial conditions are taken from a "cold start" in ACCESS-OM3 (e.g., WOA2023 January).

Key ACCESS-CM2 experiments are also listed (choose "ACCESS-CM2" under ACCESS model). When evaluating CM3 we encourage comparisons between CM2 and CM3.

"OM3 version" is the ACCESS-OM3 release each run's OM3 *build* (the compiled model) is based on; most CM3 runs use a development build a few commits after that release (see Model build). Where known, Model build also shows which access-om3-configs commit the run's ocean *configuration* was copied from ([access-cm3-configs#55](https://github.com/ACCESS-NRI/access-cm3-configs/issues/55)).

This data, and the configurations they are based on, are licensed by 
[CC-by-4.0](https://creativecommons.org/licenses/by/4.0/) and therefore can be freely shared, 
distributed and modified. Users of ACCESS-NRI models, data, tools or expert support are required
 to clearly include an [acknowledgement](https://www.access-nri.org.au/resources/acknowledging-us/)
  in all publications/reports/public releases.


{#- The table is constructed from experiments.yaml (next to this file). Edit that file to add or change an experiment.
    The filter bar and sorting come from js/experiments-table.js and css/experiments.css, shared with the
    access-om3-configs Experiments page: each control in the filter bar filters, and hides, the column of its name. -#}
{%- set CONFIG = "https://github.com/ACCESS-NRI/access-cm3-configs/tree/" -%}
{%- set UM = "https://github.com/ACCESS-NRI/UM/tree/" -%}
{%- set OM3 = "https://github.com/ACCESS-NRI/ACCESS-OM3/tree/" -%}
{%- set OM3_CONFIGS = "https://github.com/ACCESS-NRI/access-om3-configs/tree/" -%}

{#- First, define macros for re-usable functionality for each table row. -#}
{%- macro store(e) -%}
{#- Buttons that copy the datastore path and the experiment's output folder (blank if not given, "Deleted" if the output is gone) -#}
{%- if e.get('deleted') -%}
Deleted
{%- elif e.get('datastore') -%}
{%- set folder = e.datastore.rsplit('/', 1)[0] ~ '/' -%}
<button type="button" class="exp-copy" data-copy="{{ e.datastore }}" title="{{ e.datastore }}">Copy datastore path</button> <button type="button" class="exp-copy" data-copy="{{ folder }}" title="{{ folder }}">Copy output path</button>
{%- elif e.get('output') -%}
<button type="button" class="exp-copy" data-copy="{{ e.output }}" title="{{ e.output }}">Copy output path</button>
{%- endif -%}
{%- endmacro -%}

{%- macro build(e) -%}
{#- Links to the UM and OM3 commits; the OM3 link says which release the build is based on -#}
{%- set b = e.get('build') or {} -%}
{%- if b.get('um') -%}[UM {{ b.um[:7] }}]({{ UM ~ b.um }}){%- endif -%}
{%- if b.get('um') and b.get('om3') %}<br>{% endif -%}
{%- if b.get('om3') -%}[OM3 {{ b.om3.commit[:7] }}]({{ OM3 ~ b.om3.commit }}) (on {{ b.om3.release }}){%- endif -%}
{%- if e.get('om3_config') %}<br>Ocean config from [{{ e.om3_config.get('branch') or e.om3_config.commit[:7] }}]({{ OM3_CONFIGS ~ e.om3_config.commit }}){% endif -%}
{%- endmacro -%}

{%- macro hidden(e) -%}
{#- These properties are available to be filtered by, but not shown in the table -#}
{{ e.model }} | {{ e.scenario }} | {{ (e.get('build') or {}).get('om3', {}).get('release', '') }} |{% if any_deleted %} {% if e.get('deleted') %}Deleted{% endif %} |{% endif %}
{%- endmacro %}

{#- Second, find the values to filter by. The Deleted column and "Show deleted" appear once a run is marked deleted. -#}
{%- set any_deleted = experiments | selectattr('deleted', 'defined') | selectattr('deleted') | list | length > 0 -%}
{%- set models = ['ACCESS-CM3', 'ACCESS-CM2'] | select('in', experiments | map(attribute='model') | list) | list -%}
{%- set scenarios = ['Present day', 'Pre-industrial'] | select('in', experiments | map(attribute='scenario') | list) | list -%}
{#- OM3 releases that exist in the YAML, newest first -#}
{%- set om3 = [] -%}
{%- for e in experiments if (e.get('build') or {}).get('om3') -%}{%- set _ = om3.append(e.build.om3.release) -%}{%- endfor -%}

{#- Show the filters #}

<div class="exp-filter">
<label>Search <input type="search" autocomplete="off" data-filter="search" placeholder="name, build, description..."></label>
<label>ACCESS model <select autocomplete="off" data-filter="ACCESS model"><option value="">Any</option>{% for m in models %}<option>{{ m }}</option>{% endfor %}</select></label>
<label>Scenario <select autocomplete="off" data-filter="Scenario"><option value="">Any</option>{% for s in scenarios %}<option>{{ s }}</option>{% endfor %}</select></label>
<label>OM3 version <select autocomplete="off" data-filter="OM3 version"><option value="">Any</option>{% for r in om3 | unique | sort(reverse=true) %}<option>{{ r }}</option>{% endfor %}</select></label>
{%- if any_deleted %}
<label><input type="checkbox" autocomplete="off" data-show="Deleted"> Show deleted</label>
{%- endif %}
</div>

{#- Show the table; rows are built from experiments.yaml #}

<div class="exp-table" markdown>

| Experiment | Base Configuration | Date completed | Description | Model build | Length (years) | ESM Datastore | ACCESS model | Scenario | OM3 version |{% if any_deleted %} Deleted |{% endif %}
|----|----|----|----|----|----|----|----|----|----|{% if any_deleted %}----|{% endif %}
{% for e in experiments -%}
| {{ e.experiment }} | {% if e.get('config') %}[{{ e.config[:7] if e.config | length == 40 and not e.config.strip('0123456789abcdef') else e.config }}]({{ CONFIG ~ e.config }}){% endif %} | {{ e.get('date', '') }} | {{ e.get('description', '') }} | {{ build(e) }} | {{ e.get('years', '') }} | {{ store(e) }} | {{ hidden(e) }}
{% endfor %}

</div>
