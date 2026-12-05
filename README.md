# Reroot: clickable prototype

Reroot keeps fruit and vegetables fresh on Qatar's rerouted supply chain. This is the clickable proof of concept for our NextGen Founders 2026 entry (Track 01: Food Security and Supply Resilience).

**Live:** https://sherboxx.github.io/Nestle/

![The Plan view of the Reroot prototype](preview.png)

## How Reroot works

1. **Route:** while Hormuz is closed, the planner takes the alternative route and its transit days.
2. **Dose:** the AI sets how much activated carbon the load needs. We make it from used coffee grounds collected from Qatar's cafés and load it with potassium permanganate. The permanganate destroys ethylene, the gas that makes fruit ripen and rot. The sachets ride in the container and the truck.
3. **Wait in clay:** when food has to wait, it waits in a clay room. This is the clay-pot cooler, rebuilt as a 10-pallet room inside a partner warehouse. Water evaporating through the terracotta walls keeps it cool and humid with no refrigerant, and it keeps working in a power cut.
4. **Watch:** sensors and a shelf-life model follow every batch from the truck to the clay room to the shelf.
5. **Shelf or rescue:** a batch near its limit is offered to a buyer who can use it in time: a busy shop, a hotel, a juice factory or a food bank.

## What you can try

| View | What it shows |
| --- | --- |
| **Plan** | Pick the produce and the origin. The planner reads today's route, sets the carbon dose for the truck and books a clay room for any wait in Doha. |
| **Monitor** | Live ethylene, temperature and humidity from each container's logger, and the AI's forecast of shelf life left on arrival. |
| **Store** | The clay rooms, with the temperature, humidity and batches inside each one. Switch on the power-cut test to see the rooms stay below the warehouse air. |
| **Rescue** | Batches near their limit go to buyers who can use them in time. The AI proposes a plan; you can change it before sending offers. |
| **Cafés** | Partner cafés fill bins with used grounds; the planner orders today's collection round. |
| **Plant** | Used grounds become activated carbon, then sachets and kits: a sample day in year 1. |

Every figure in the prototype is illustrative: it comes from our cost and impact model, not from live sensors. The clay-room climate comes from an evaporative model calibrated to MIT D-Lab's clay pot cooler measurements in Mali; we will measure it in Round 2.

## Run it locally

It is a single self-contained page: open `index.html` in a browser. Only the fonts load from Google Fonts. Each view has its own link, such as `#store` or `#rescue`.

## Credits

- Poppins and Inter fonts from Google Fonts, SIL Open Font License.
- Clay pot cooler data: MIT D-Lab and World Vegetable Center, Mali.

An independent team project for the NextGen Founders 2026 hackathon.
